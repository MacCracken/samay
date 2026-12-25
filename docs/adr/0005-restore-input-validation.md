# ADR 0005 — Input validation on snapshot restore

**Status**: accepted (2026-07-21, v0.7.0 / M5 security audit). **Amended** 2026-11-01 (v1.4.3):
the "wrong type" half of this contract had only reached nested requirements. Every record field and
container is now checked, a collection of the wrong type refuses the snapshot, two records under one
key refuse it, a node past the profile limit refuses its scheduler, and a dropped record is counted
and logged. Restore also checks each node against its tasks
([ADR-0007](0007-reservation-lifecycle.md)).
**Amended** 2026-11-02 (v1.5.1): see *Readers that refuse what no writer wrote* below.
**Amended** 2026-12-24 (v1.5.2): see *What bayan refuses since 1.11.2* below.
**Amended** 2026-11-02 (v1.4.5): point 3 bounded neither bytes nor memory, and
[ADR-0014](0014-what-a-document-may-cost.md) replaces its claim. Constructors now settle the same domain
restore reads, so a value comes back as it was built, and the derived leaf types gain readers that
refuse. See *Constructors agree with restore* below.

## Context

M4 added JSON `Serialize`/`Deserialize` for every public type, including
`TaskScheduler_to_json_str`/`_from_json_str` as a full scheduler+cron snapshot/restore.
The M5 security audit ([`docs/audit/2026-07-21-audit.md`](../audit/2026-07-21-audit.md))
found that the restore path trusts its input: the `*_from_jsonv` deserializers read each
field with a defaulting helper (`_jv_str` returns `0` for a missing/non-string field) and
store it verbatim into the reconstructed struct.

Because Cyrius has no bounds checks and `0` is the null/None `Str` sentinel, a snapshot
that merely **omits a required field** produces a half-initialized struct that faults
later — a null-`Str` deref (`str_len(0)` reads address 8) on re-serialization (F1), a
null map-key `str_eq(0,0)` crash during restore (F2), or a null nested
`resource_requirements` deref on the next schedule pass (F3). All three are deterministic
SIGSEGV denial-of-service, reproduced with running PoCs. Out-of-range scalars were also
accepted unchanged — an unclamped `priority` silently i64-overflows (F6), negative memory
is stored (F7) — diverging from the Rust oracle, whose serde deserialize **rejects**
missing required fields and out-of-domain typed values (`u8` priority, `u64` memory) for
free.

If snapshots can arrive from disk or the network, they are untrusted input crossing a
weak boundary.

## Decision

Validate at the restore boundary, matching Rust serde's fail-closed semantics:

1. **Reject on missing/invalid required fields.** Each `*_from_jsonv` reads its required
   `Str` fields and nested structs into locals and returns `0` (parse failure) if any is
   absent or the wrong type — for `ScheduledTask.{task_id,name,description,agent_id}` +
   `resource_requirements`, `NodeCapacity.node_id`, `CronEntry.{name,expr,task_template}`,
   `CronTaskTemplate.{name,description,agent_id}` + `resource_requirements`, and
   `TrainingJobTemplate.{model_id,dataset}`. Container deserializers already skip null
   sub-records, so a malformed record is **dropped, not fatal**; a structurally-sound
   snapshot restores unchanged.
2. **Clamp numeric-domain fields on restore**, as the constructors do: `priority` → 1–10,
   `status` → valid enum range, and the u64-domain node fields (memory/disk/running_tasks,
   via `_jv_uint`) → ≥0.
3. **Bound restored collection sizes** — `SAMAY_JSON_MAX_ITEMS` (100000) caps the `tasks`,
   `nodes`, `entries`, and `accel_profiles` arrays; a larger array rejects the snapshot.
   This closes the unbounded-allocation / OOM vector of the hash-collision (F4) and
   quadratic-sort (F5) DoS findings.

## Consequences

- **Every confirmed crash (F1–F3) is closed**, and the input-validation divergences from
  Rust (F6, F7) are restored to parity. Re-verified by re-running each finding's PoC to a
  clean reject/exit-0, plus permanent regression guards (`test_sec_*` in `tests/samay.tcyr`).
- **Contract change (intended):** a record type with missing required fields now
  deserializes to `0` (rejected) instead of a poisoned struct. The M4 malformed-input test
  that asserted `{}` → a defaulted struct encoded the vulnerable behavior and was updated
  to assert `{}` → `0` for record types. Container types (`{}` → empty scheduler) are
  unchanged — they have no required scalar fields.
- **Not fully closed here (tracked follow-ups, non-ship-blocking):** the within-cap cost of
  the O(n²) insertion sorts (F5 → stable O(n log n) sort + terminal-task pruning) and the
  unseeded-FNV hash-collision blowup (F4 → upstream stdlib hash seeding, a `lib/` change
  samay may not make), plus the cron aggregate-work budget (F8/F9). The size cap bounds all
  of these to a finite worst case; eliminating the residual is deferred rather than risk a
  sort rewrite destabilising the M5 determinism guarantee ([ADR-0004](0004-deterministic-tie-breaks.md)).
  F5 closed in v1.4.0 ([ADR-0011](0011-bounded-task-history.md)) and F8/F9 in v1.4.1
  ([ADR-0012](0012-cron-burst-budget.md)). **Amended 2026-11-02 (v1.4.5):** "the size cap bounds all
  of these to a finite worst case" was not true of memory. The cap is checked after the parse, and
  bayan's tree takes up to 88 times the text, so 10 MB took 868 MiB first. ADR-0014 limits the bytes
  and the parse itself.
- Fail-closed on a bad record means a corrupt snapshot loses that record silently. For a
  scheduler restoring its own well-formed snapshot this never triggers; it only drops
  attacker/corruption-injected records, which is the desired posture.
  **Amended 2026-11-01 (v1.2.1, v1.2.2):** this does not hold for every accelerator profile.
  ai-hwaccel refuses out-of-range values since 2.5.5, and that can reach a profile samay
  wrote itself ([issue](../development/issues/archive/2026-11-01-ai-hwaccel-profile-bounds.md)).
  2.5.6 raised the bound on TPU chips to 16,384, so real pods restore. Past the bounds the
  node stays without that profile. That is a valid record, not corruption, so samay logs it.

## Constructors agree with restore (v1.4.5)

Clamping on restore only helps if the constructors clamp to the same domain. Where they did not, a
value went out as one thing and came back as another, and nothing said so:

| Value | Constructor through 1.4.4 | Restore | Now, both |
|---|---|---|---|
| Node cores past 1e18 | kept | 0 | stop at 1e18, as a requirement's do |
| Node cores NaN | kept, written as `null` | node dropped | 0 |
| Node cores, memory or disk negative | kept | 0 | 0 |
| Node id empty | registered | record dropped | `register_node` answers 1, logs, registers nothing |
| Training method samay does not know | kept: "unknown", GPU or TPU | LoRA: GPU only | kept |
| Missed-schedule policy not `CRON_SKIP` | kept | `CRON_CATCHUP` | `CRON_CATCHUP`, as it already acted |
| `network` not 0 or 1 | kept | 1 | 1 |

Restore keeps an unknown training method rather than the constructor refusing one, for the reason it
keeps an unknown `accel_req`: a newer samay may know it, and what this one does with it, ask for a GPU
or a TPU, is the safe reading.

The five types with `#derive(Serialize)` decode through code the compiler emits, which cannot refuse
anything: `{}` gives a `SchedulingDecision` of null Strs, which crashes the first writer it meets.
samay's own readers never used it. `resource_req_from_json_str`, `cron_expr_from_json_str`,
`scheduling_decision_from_json_str`, `preemption_action_from_json_str` and
`scheduler_stats_from_json_str` read the same text, require every field the derive writes, and answer
0 for one missing or of the wrong type.

## Readers that refuse what no writer wrote (v1.5.1)

The 1.5.1 audit found readers accepting records samay never wrote:

- **A requirement needs all six fields** the derive writes, as this ADR said and the reader did not:
  `{"cpu_cores":1}` read as a request for nothing else. Every release since 1.0.2 writes all six.
- **An accelerator profile needs its type, device and memory,** which ai-hwaccel's writer has always
  given. A `{}` restored into a 184-byte profile, so a 58 MB document of them took 1.2 GB.
- **A decision's score must be finite.** 1e400 read as +Inf, wrote back as `null`, and did not read again.
- **A field that is never None is never null.** A constructor given 0 for a task's name, a node's id or
  any other required Str now stores the empty Str. Kept as 0, the task was placed and counted, and the
  first snapshot that met it crashed the process.
- Optional keys added since are refused when of the wrong type: `held_profiles`
  ([ADR-0018](0018-a-task-records-its-devices.md)), `disabled_seen` and `reset_from`
  ([ADR-0006](0006-cron-expression-model.md)).

## What bayan refuses since 1.11.2 (v1.5.2)

bayan 1.11.2 refuses three kinds of document it used to read, and 1.5.2 is the first release on a bayan
that new. Refusing a document loses every record in it, so samay decides each one itself:

| In the document | 1.5.1 on bayan 1.11.1 | bayan 1.11.7 alone | 1.5.2 |
|---|---|---|---|
| A string with bytes that are not UTF-8 | read | document refused | read |
| A number past the largest double, `1e400` | clamped, or refused in a score | document refused | as 1.5.1 |
| An integer from 2^63 to 2^64 - 1 | document refused | a type samay's readers did not know | stops at 2^63 - 1, except in the two places below |
| An integer past 2^64 | document refused | read as a double | stops at the end of the range, with the same exceptions |
| The integer `-0` | 0 | the double -0.0 | as bayan reads it: see below |
| A string with a raw control byte | read | document refused | document refused |

- **Bytes that are not UTF-8 are read, and are the same bytes afterwards.** samay writes a name as the
  caller gave it, so a node named in Latin-1 is in snapshots samay wrote itself. A document bayan refuses
  is parsed once more from a copy in which each byte past 0x7F is a character of its own, U+F700 and the
  byte, and the tree gets the bytes back before a reader sees it. Reading `E9` as the character it is in
  Latin-1 was the other choice, and it is wrong here: names are keys. The restored node would no longer
  be the one that registers again under its own name, and the same name in Latin-1 and in UTF-8 would
  become two records under one key, which refuses the snapshot. It has two costs, both only in a document
  that is parsed twice. An escape from `\uF780` to `\uF7FF` cannot be told from a marked byte and reads as
  that byte; samay escapes only control characters. And keys are compared as marked: a key written raw and
  the same key written as an escape are two keys, and a raw byte beside the escape of its mark is a
  duplicate, which refuses the document. samay reads and writes no such key.
- **The writer is unchanged,** so 1.5.1 and 1.5.2 read each other's snapshots, and a stricter reader
  still refuses one with such a name.
- **An integer past the range stops at its end**, as `1e19` already did, and in a flag it is set. Two places
  take an i64 or nothing, because the end of the range would name something that is not there:
  - **A device's type, id, memory and chip count.** ai-hwaccel's reader takes a plain integer and reads
    anything else as 0. Through 1.5.1 a type of `1e19`, `1.5` or `0.5` came back as a CPU, and a pod with
    `"tpu_chips":"8"` as one with no chips, and nothing said so. samay now refuses the device and logs it, and
    the node stays, as it does for a device ai-hwaccel finds out of range. Two things that are not an i64 still
    pass. A double that is 0, such as `-0` or `0.0`, is that 0. A chip count of `null` is one not given, which is
    how ai-hwaccel reads a null, and a profile may leave its chip count out. A device's other numbers are
    optional, and one that is not an i64 reads as not given.
  - **A task's `held_profiles`.** One in the list drops the task, as `1e19` did, and the restore logs it.

  Every other integer samay reads takes a fraction's whole part, as it did.
- **`-0` keeps its sign where samay reads a double,** in a core count and a score. It is 0 where samay reads an
  integer, and where samay or ai-hwaccel takes an i64 or nothing it is not one: `numa_node` reads as not given, and
  `held_profiles` drops the task. A device's type, id, memory and chips read it as 0.
- **A raw control byte is not JSON,** and samay has always escaped one, so no snapshot of its own holds it.
