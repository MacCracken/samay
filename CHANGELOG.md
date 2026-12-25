# Changelog

All notable changes to Samay are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com/); this project adheres to
[Semantic Versioning](https://semver.org/).

## [1.5.2] — 2026-12-24

**cyrius 6.7.24, and a snapshot that still reads.** bayan refuses three kinds of document it used to
read, and a refused document is a lost scheduler: one node named in Latin-1 was enough. samay now decides
each case itself, and what it writes is byte for byte what 1.5.1 writes. **1,830 tests**, up 95.
**⚠ Some hand-written documents answer differently:** see *Changed*. samay writes none of them.

### Toolchain and dependencies

- cyrius 6.7.18 → 6.7.24, bayan 1.11.1 → 1.11.7, ai-hwaccel 2.5.6 → 2.6.0, `lib/` vendored again from
  empty. The floor stays at 6.7.10, where the suite passes at the new deps.
- **samay no longer compiles against a bayan before 1.11.3.**

### Fixed — with the new bayan, one name could refuse the whole snapshot ([ADR-0005](docs/adr/0005-restore-input-validation.md))

bayan refuses a string holding bytes that are not UTF-8 since 1.11.2. samay writes a name as its caller gave
it, so its own snapshots can hold one. With bayan 1.11.7 under it, 1.5.1's reader answers 0 for such a
snapshot, and its writer leaves out a device whose name holds such a byte.

- **A document refused for such text is parsed again** from a copy bayan accepts, and the strings get their
  own bytes back. A name restores as it was written, so a node that registers again under it is still the
  same node. A document bayan accepts takes one parse, as before.
- **Both parses keep to ADR-0014's limit** of ten times the document
  ([ADR-0014](docs/adr/0014-what-a-document-may-cost.md)).
- **`1e400` still clamps.** bayan refuses a document for one by default, even in a key samay does not read.

### Fixed — a device came back as another one

ai-hwaccel's reader takes only a plain integer for a number. A hand-written device with `1e19`, `1e400`,
`1.5` or `0.5` for its type came back as a CPU, for its id as device 0, for its memory with none, and for its
chips as a pod with none, and nothing said so. A chip count of `"8"` or `true` read as none too. The node now
comes back without that device, and a log line says why. An integer of 2^63 or more, for which 1.5.1 refused
the whole document, is one of these too. `-0` and `0.0` are still 0, and a chip count of `null` is still one
not given.

### Fixed — a null name crashed the writer

A setter can leave a required name, id or description null, and writing such a record crashed the
process. The writer now answers 0 and logs why.

### Changed

- **An integer past an i64 stops at the end of the range**, as `1e19` already did, and in a flag it reads
  as set. Through 1.5.1 it refused the document. Two places do not clamp. A device is refused for one in its
  type, id, memory or chip count, as above, and any other number of a device reads as not given. A task is
  dropped, with a log line, for one in its `held_profiles`, as it was for `1e19`.
- **A raw control byte inside a string refuses the document**, where 1.5.1 read it. That is bayan's rule
  since 1.11.2 and JSON's. samay has always escaped them.
- **The integer `-0` is the double -0.0**, by bayan's rule since 1.11.2. In a core count or a score it is kept
  and written as `-0.0`, where 1.5.1 wrote `0.0`. A device's optional number, such as `numa_node`, reads as not
  given, where 1.5.1 read 0, and in `held_profiles` it drops the task. Everywhere else it is still 0.
- **An escape from `\uF780` to `\uF7FF` reads as one byte** in a document that is parsed a second time, where
  those characters mark such bytes. In any other document it is the character, as before.
- **A duplicate key that is not ASCII can be judged differently.** A document that bayan refuses and that holds
  any byte past 0x7F is parsed a second time, where a character written raw and the same one written as an
  escape are two keys. So a document with both is read, where 1.5.1 refused it; and a key that is one raw byte
  beside a key that is its mark (`\uF780` to `\uF7FF`) is refused as a duplicate, where 1.5.1 read it. samay reads
  and writes no such key.

### Not changed — decisions

`scripts/placement-differential.sh 1.5.1 WORKTREE 1500` gives the same output from both, over 1,166,053 lines.

### Performance

1.5.1 on cyrius 6.7.18 against 1.5.2 on 6.7.24, in user-space cycles read from the CPU's counters, the
least of three or more alternating runs. The gain is the compiler's, the stdlib's and bayan's. bayan stops the
first parse at the first byte that is not UTF-8, so a document parsed twice gains least when that byte
stands at its end.

| | Cycles |
|---|---|
| Restore 5,000 tasks, nodes or cron entries | −42 to −45% |
| Restore 5,000 tasks, one with a Latin-1 name (parsed twice) | −4 to −35%, by where the name stands |
| Write 5,000 tasks | −70% |
| The 16 benchmark rows | −23 to −47% |

Per row in [benchmarks.md](docs/benchmarks.md).

### CI

- **A failed download of the toolchain installer passed as an installed toolchain**, because `curl … | sh`
  runs an empty script and succeeds. Both workflows now download it first, with retries, and then run it.

### Tests

- Every byte alone, and all of them together, through a write and a restore; UTF-8 beside a raw
  byte; overlong, surrogate and cut-short sequences; the characters the second parse uses, in clean text
  and in text that needs them. Names as keys in a scheduler and a cron table, and a device's name.
- Numbers on both sides of 2^63 and 2^64 and past the largest double, in unsigned, signed, flag and
  core-count fields, in a cron mask, and as a device's type, id, memory and chip count. Fractions there too,
  `0.5` among them, and a chip count that is no number.
- The fuzz harness puts `18446744073709551615`, `18446744073709551616` and a raw byte where values
  belong. The first run stopped on the harness's own sum, which wrapped for two requests at the top of
  the range. It saturates now. Other seeds made it divide by zero, where one mutation had cut a document
  to nothing and a second drew a place in it. It leaves such a document alone now.
- Mutation, run locally over all of `src/json.cyr`, the only library module this release changes: of 592
  mutants 558 fail a test, 2 do not compile, and 32 survive, each read and listed in
  `scripts/mutation-baseline.txt`. The other modules were not mutated again.
- The suite, demo, examples and harnesses exit through `SYS_EXIT`, which agnos numbers differently. The suite
  passes as an agnos program under mirshi, which runs one on a Linux host: 1,817 assertions, fewer because the
  stdlib maps no memory on agnos.

### Docs corrected

- The roadmap and `state.md` said no consumer had moved past 1.1.x. kavach 3.14.9, daimon 2.5.6 and
  stiva 3.2.0 declare 1.5.1, and stiva reads its cron watermarks back.
- `state.md` said zugot's recipe describes a Rust crate. It describes this library at 1.5.1.
- ADR-0014's ratios are measured again on bayan 1.11.7, whose tree is smaller: at most 6.5 times what
  samay writes, was 7.1, and 34 to 40 times for nested empty arrays, was 66 to 88.
- `state.md` and the architecture overview said `#derive(Serialize)` needs a `Str`. Since cyrius 6.7.10 it
  writes a `: cstring` field too. samay keeps `Str` ([ADR-0003](docs/adr/0003-str-string-representation.md)).
- LICENSE's notice says version 3 of the License only, which is what GPL-3.0-only means.

### Known limits, documented

- A name with bytes that are not UTF-8 is still written as it is, so stricter JSON readers refuse the file.

### Not verified

- **No consumer was rebuilt** on 1.5.2.
- **No run on the agnos kernel.**

## [1.5.1] — 2026-11-02

**A P(-1) audit of everything to date, and restore's parse tree freed.** Four independent auditors
worked on copies of 1.5.0: placement and the task lifecycle, cron, snapshots, and whether the tests
and docs tell the truth. Each was told to run things, not read them, and no finding counted until its
reproducer had been rerun here. Twenty findings are fixed, three are documented as limits, and fifteen
tests that could not fail now can. **1,735 tests**, up 213. **⚠ Some calls answer
differently:** see *Changed*.

### Fixed — devices double-booked after a restore ([ADR-0018](docs/adr/0018-a-task-records-its-devices.md))

Restore rebuilt device holds by replaying reservations in placement order, and a task that finished
between two others changed the replay: on a node with a GPU and a Gaudi, the restored scheduler put two
tasks on the GPU and offered the Gaudi that one of them was running on. Shares repacked the same way,
and so did a node re-registering with the same hardware. Found by two auditors apart.

- A task holding devices now writes their profile indices with it, `"held_profiles":[...]`, and a
  restore takes exactly those where they fit the node, or chooses again and logs it.
- Re-registering a node carries each task's devices over by index.
- The auditors' random invariant checker failed 52 times in 1,500 steps on 1.5.0 and fails none in
  32 runs of 3,000 steps now.

### Fixed — a 1 MB snapshot took 87 seconds to restore ([ADR-0018](docs/adr/0018-a-task-records-its-devices.md))

Holding several devices picked them one walk at a time, and nothing limited a node's profiles: one task
holding 32,000 devices made restore quadratic. A node now has at most `SAMAY_MAX_NODE_DEVICES` (1,024)
profiles, and whole devices are held in one walk of a rank order the node keeps. A thousand tasks each
holding 1,024 devices restore in 0.17 s.

### Fixed — restore's parse tree stayed on the heap ([ADR-0014](docs/adr/0014-what-a-document-may-cost.md))

Every restore left its tree, about six times the document, allocated for good. The tree now goes in a
mapping of its own, returned when the reader is done: no reader keeps a pointer into it, which the
suite checks by running every restore with the tree unmapped. Where no mapping can be had (agnos, cx)
it uses the heap as before. The parse budget now counts bytes as `alloc()` takes them, rounded to 8,
which is what its ratios were measured in.

| Restore of 100,000 | Heap left behind, 1.5.0 → 1.5.1 | Memory in use after | Time |
|---|---|---|---|
| tasks (46 MB) | 282 → 44 MiB | 329 → 93 MiB | 1.90 → 1.85 s |
| nodes (20 MB) | 172 → 70 MiB | 195 → 91 MiB | 0.99 → 0.97 s |
| cron entries (40 MB) | 286 → 45 MiB | 327 → 87 MiB | 1.81 → 1.83 s |

Peak memory is within 1%: the tree is still read whole.

### Fixed — over-commitment was forgotten ([ADR-0007](docs/adr/0007-reservation-lifecycle.md))

- **A node smaller than what its tasks hold counted at zero**, after a re-registration or a restore,
  and the next release gave back the whole amount: 12 cores held on an 8-core node, then 6 freed, sold 6
  more. Cores, memory and disk now go below zero there, as devices already went past capacity. An
  ordinary placement still stops at zero, so no ordinary decision changes.
- **A node registered after a restore that lacked it** was charged nothing for the tasks holding it.
- **`preempt_if_needed` counted released capacity as held** and stopped a second job where one sufficed.
  It now reconciles first, as a pass does.

### Fixed — cron ([ADR-0006](docs/adr/0006-cron-expression-model.md))

- **One bad clock reading fired a burst.** A reading more than 3 hours behind re-anchored every
  watermark, and the next correct one fired up to 1,000 duplicates an entry as catch-up. The watermark
  before a reset is now kept, on the wire too, and what had fired does not fire again.
- **A short wait flooded the log and the heap:** a line and about 320 bytes per entry per check, while
  the clock was behind. It is said once per entry, and a held check costs what a quiet one does.
- **Changing an entry's schedule fired the new one for time before it existed**, 209 tasks after an
  outage, and gave up the old one's debt in silence. A changed schedule starts fresh and logs what the
  old one gives up; the same schedule keeps its place as before.
- **A disabled entry repeated "giving up" after every restart**, counting its downtime. `disabled_seen` is
  on the wire.
- **`CronEntry_set_enabled(e, 2)` left an entry dormant until a restore.** Only 0 is disabled now.
- **Restore accepted masks that never match** (an empty field, Sunday as 7, minute 60), and the entry
  never fired; and read missing star flags as 0, which fired `0 0 1 * *` daily. Dead masks are refused,
  and missing flags are read from the masks.
- **`cron_expr_next_after` wrapped negative** near the top of i64.

### Fixed — readers and writers ([ADR-0005](docs/adr/0005-restore-input-validation.md))

- **A requirement needs all six fields**, as ADR-0005 already claimed.
- **An accelerator profile needs its type, device and memory.** `{}` profiles made a restore take 20
  times its document.
- **A score must be finite.** **A request's device keys are written as placement reads them**, so a 0
  left by a setter writes 1.4.6's bytes.
- **A null name, id or other required Str becomes empty** in every constructor. Kept as 0, one task
  crashed every snapshot of its scheduler. `register_node` refuses a node with a null id.
- **Names and ids cannot forge log lines:** a control byte prints as `?`.
- **Three returned vectors had no out-of-memory guard** (ADR-0009). CI's allocation gate now covers
  `vec_new` and `map_new_str` as well as `alloc`, and fails on 1.5.0.

### Changed — what answers differently

- **An over-committed node shows negative free cores, memory or disk**, in memory and in a snapshot.
- **Replacing a cron entry with a different expression starts it fresh** and logs; 1.5.0 kept the watermark.
- **`CronEntry_set_enabled` with any non-zero value enables.**
- **`node_capacity_add_accel` past 1,024 profiles adds nothing**, and logs; a snapshot with such a node is
  refused.
- **Restore refuses** a requirement missing a field, a profile with no type, device or memory, a
  decision with a non-finite score, a cron mask no expression produces, and a wrong-typed
  `held_profiles`, `disabled_seen` or `reset_from`.
- **Constructors store the empty Str for a null required Str.**

### Wire

- `"held_profiles":[...]` on a task holding devices, written by the scheduler's snapshot.
- `"disabled_seen":1` on a disabled cron entry that has said what it gave up, and `"reset_from":N` on an
  entry whose clock reset.
- All three are written only when set, and readers before 1.5.1 ignore them. A snapshot without devices
  or such entries is byte for byte what 1.5.0 writes.

### Not changed — every other decision

`scripts/placement-differential.sh` builds one harness against two releases and compares every
decision, log line and node state. Against 1.5.0, over 3,000 seeded scenarios and 16 probes, 702
scenarios differ, every one after a node re-registers, where 1.5.1 keeps devices and counts
over-commitment; the probes are identical. The same script confirms the 1.4.6 claim: 1.4.5 and 1.4.6
are identical.

### Performance

The bench rows moved by 1% or less, except two. `schedule_pending_stuck_2000` is 7.3% slower, 1.88 to
2.01 ms: each stuck task's log line is now checked byte by byte for control characters. And
`cron_expr_matches`, 3.8%, whose source did not change.

### Tests

- **Every fix above has a test**, among them the double-booking scenarios, the random invariant checker's
  shapes, each cron fix through a snapshot, over-commitment through a re-registration and a restore,
  and the ceiling.
- **Fifteen weak tests closed**, each shown weak by an auditor's mutant that passed the whole suite:
  restore's capacity check per axis, a SCHEDULED task's lost reservation, a refused completion,
  preemption's victim status and priority classes, PREEMPTED tasks and statuses, re-registration's
  answer, a training job's target, a negative cron watermark, the equal-copy release by type, the
  documented constants, a copied share, two parser edges, and four log lines' details.
- **Whole-source mutation**, run locally: 1,710 mutants, 1,498 killed, 204 survive, 8 do not compile.
  The first run left 114 new survivors in 1.5.1's code. New tests kill 62: the rank order and what
  whole-device requests take, checked on 40 nodes against an order written out plainly; every kind of
  device record that does not fit; orphans wherever the missing node sorts; preemption beside a task
  finished by its transition; a cron schedule changed in each field, and a reset at its exact instant
  and under the burst budget; the names in log lines. Nine went with code no call could reach: an
  argument of the share pick that every caller passed as -1, and three readers' checks for a tree
  `_restore` never hands them. The other 43 are read and accepted: bounds whose edge gives the same
  answer or never comes, three `0 - 1` sentinels becoming `0 - 2`, returns nothing reads, stores of
  zero into fresh memory, the rank order's cache and a heap sort that also sifts its leaves, which
  change speed and not answers, `_parse`'s check for a null text no caller passes, and `_restore`
  clearing a refused tree that bayan already answers as 0.
  `_MAPS_HELD` counts restore mappings so a test sees each one given back, and another sees the pages
  go. Three accepted survivors from earlier releases are now killed.

### Docs corrected

- 1.5.0's "ADR-0017's check is 2.5 points" of the placing row is 1.7; the device rewrite is the other 2.2.
- ADR-0014 and a test said the expansion test restores the worst shape samay writes; it restores one
  at 6.5 times its text, the worst being 7.2.
- The getting-started guide's fmt loop missed two of the file sets CI checks.
- ADR-0013 claimed device counts stayed exact through a restore.

### Known limits, documented

- A cron clock at or before 1970 cannot anchor a watermark, and logs a step back.
- A name with bytes that are not UTF-8 is written as it is: samay reads it back, but stricter JSON
  readers refuse the file.
- Changing a placed task's requirement through `ScheduledTask_resource_requirements` changes what its
  release gives back. Change a request before it is placed.

### Not verified

- **No consumer was rebuilt.** kavach, daimon and stiva are still on 1.1.x.

## [1.5.0] — 2026-11-02

**Several GPUs, or a share of one.** A request can ask for four devices on one node, or for half a
GPU, and CPU work goes to accelerator nodes last. A request that uses neither places and writes as it
did, proven against real 1.4.6 binaries. **1,522 tests**, up 117. This ships ahead of consumer
adoption, by the maintainer's call: no consumer has moved past 1.1.x. **⚠ Decisions change** for CPU
work on a fleet with accelerator nodes, and a release before 1.5.0 must not restore a snapshot that
holds a multi-device task: see below.

### Added — several devices, or a share of one ([ADR-0016](docs/adr/0016-several-devices-or-a-share-of-one.md))

- **`resource_req_with_devices(req, n)`** asks for `n` whole devices on one node, and
  **`resource_req_with_share(req, thousandths)`** for a share of one device. `SAMAY_ACCEL_WHOLE` is
  1000. Both return `req`, and the last one called wins. Out of range settles: fewer than one device
  is one, and a share of 0 or less, or 1000 or more, is the whole device.
- **`ResourceReq` gains `accel_devices` and `accel_share`**, with accessors. `resource_req_new` keeps
  its six arguments and builds one whole device, so exclusive stays the default.
- **A share joins a device already in use** before it takes an untouched one, so whole devices stay
  whole. Whole devices go by ai-hwaccel's ranking, as before.
- **A TPU pod is one device**, still shared by chips. A share does nothing on a pod.
- **A release gives back every device a request took**, and preemption's check takes them all away
  before asking whether the task would fit.

### Changed — CPU work goes to accelerator nodes last ([ADR-0017](docs/adr/0017-cpu-work-goes-to-accelerator-nodes-last.md))

- **For a `REQ_NONE` request, a node with no accelerator beats any node with one**, whatever their
  utilization. Within each group best fit is unchanged. Through 1.4.6 such work could fill the only
  GPU node's cores while a CPU node had room, and GPU work then waited with its device free.
- A requested node still comes first, and CPU work still goes to an accelerator node when no other
  fits. A fleet of one kind of node decides as before.
- Over the differential below, 1.5.0 places 111,098 tasks where 1.4.6 placed 110,874.

### Changed — the wire ([ADR-0016](docs/adr/0016-several-devices-or-a-share-of-one.md))

- **Only a request that is not one whole device writes `accel_devices` and `accel_share`**, after
  `disk_mb`. Any other snapshot is byte for byte what 1.4.6 writes. Every reader takes both forms,
  and a key of the wrong type refuses the record.
- **The derive's `ResourceReq_to_json` writes both keys always**, so its text grows by 37 bytes.
- **⚠ A release before 1.5.0 must not restore a snapshot that holds a multi-device task.** Checked on
  a real 1.4.6 binary: it reads the snapshot, drops the keys, replays one GPU for a four-GPU task, and
  places the next GPU task on a device that task is using. A share read by 1.4.6 counts as a whole
  device, past capacity, so nothing is offered twice.

### Performance

1.4.6 against 1.5.0, 1.4.6's bench file built against each `src/`, seven rounds interleaved on one
pinned CPU. Rows not listed moved by 1% or less.

| | 1.4.6 | 1.5.0 |
|---|---|---|
| `node_can_fit_gpu` | 166 ns | 59 ns |
| `node_can_fit` | 16.0 ns | 14.9 ns |
| `cron_expr_matches` | 18.7 ns | 18.3 ns |
| `schedule_pending_place_500` | 18.1 ms | **18.8 ms (+4.0%)** |

Whether a node fits now counts free devices and stops at enough, where 1.4.6 ranked every profile;
only a hold ranks. Placing CPU work costs 4.0%: with ADR-0017's check switched off the row reads
18.5 ms, so the check is about 1.7 points of it and the device rewrite the other 2.2. (Corrected in
1.5.1: this said 2.5 points.) New rows: `node_can_fit_4_gpus` 148 ns,
`node_can_fit_share` 61 ns, `best_fit_cpu_100_mixed` 7.8 µs.

### Not changed — decisions for a request that uses neither

- **Built with ADR-0017's ranking switched off, 1.5.0 matches 1.4.6 byte for byte** over the
  differential 1.4.6 introduced: 3,000 seeded scenarios of four passes and 16 probes, 2,332,935 lines
  of decisions, logs and node states. So the device rewrite changed no decision, and ADR-0017 is the
  only thing that does.
- **1.5.0 rewrites a busy 1.4.6 snapshot byte for byte**, with GPU, TPU and CPU work on it, and the
  next GPU task lands where 1.4.6 puts it.

### Tests

- **Constructors:** defaults, each setter, the last call winning, every out-of-range value, a copy,
  and zeros left by setters.
- **Shares:** two halves fill a GPU and nothing more fits, 999 and 1 make a device, a release gives
  back only its own share, a share joins a shared device, and untouched devices keep their ranking.
- **Devices:** four distinct profiles, not one four times; the best by ranking; a release by an equal
  copy, which takes one request's worth and only holds equal in every field; never another task's
  hold; replayed holds with too few free, whichever way the full ones rank; two pods for two devices.
- **Scheduling:** a four-GPU task finds the node with four, halves share, a two-GPU victim, two
  one-GPU tasks that are not one victim, and a restore that holds as many devices as before.
- **Wire:** one whole device writes 1.4.6's bytes, each field round trips, the derive's text and
  older text read, every value settles, and wrong types are refused.
- **CPU work:** a tie, a busier CPU node, no CPU node that fits, GPU work, a requested node, a node
  with only a CPU profile, and 64 tasks over 32 CPU and 32 GPU nodes.
- `docs/examples/sharing.cyr`, which CI runs.
- **Whole-source mutation**, run locally: 1,428 mutants, 1,251 killed, 169 survive, 8 do not compile.
  The first run left 32 new survivors in the new code. New tests, and simpler code for release and
  for preemption's check, dealt with 18. The other 14 are read and accepted: two `0 - 1` sentinels
  becoming `0 - 2`, six bounds where the value at the edge gives the same answer, the hash's mixing
  steps and an empty-profile shortcut, which change speed and not answers, and three returns nothing
  reads. The fuzz seed now holds a two-GPU task and two shares.

### Not verified

- **No consumer was rebuilt.** kavach, daimon and stiva are still on 1.1.x, and none builds a request
  with devices or a share yet.

## [1.4.6] — 2026-11-02

**A pass skips what it already knows fits nowhere.** A placement pass walked every node for every
pending task, so a stuck queue cost the same walk on every pass for as long as it waited. Now a pass
records each requirement that fit nowhere and the most any node has free, and refuses what those rule
out without the walk. Every decision is the one 1.4.5 makes, proven against real 1.4.5 binaries.
**1,405 tests**, up 83. No public function, argument or wire byte changed. This finishes the 1.4.x
repairs.

### Changed — a pass only walks the nodes when it might find one ([ADR-0015](docs/adr/0015-a-pass-only-fills-nodes.md))

Within a pass nodes only fill: a placement takes capacity and a device, and nothing comes back until
the next pass. So a requirement that fit no node earlier in the pass fits none later.

- **Shapes that fit nowhere are recorded.** A later requirement asking for the same cores, memory,
  accelerator, chips and disk is refused without a walk. Most stuck queues repeat a few shapes.
- **The most cpu, memory and disk free on any one node** are taken once per pass. A requirement past
  any of them is refused the first time too, which is how a full fleet refuses most of its queue.
- **A placement that leaves a node with more than it had resets both.** Only setters can build one: a
  negative amount, a node a hair below zero cores, a TPU profile with fewer than no chips.
- Every stuck task is still logged on every pass, as before.

| One pass, pinned, logs to `/dev/null` | 1.4.5 | 1.4.6 |
|---|---|---|
| 100,000 stuck tasks, one shape, 100,000 nodes | 756 s | 0.18 s |
| 20,000 stuck, one shape, 20,000 nodes | 9.54 s | 42.9 ms |
| 20,000 stuck, each a different size past every node | 9.54 s | 41.5 ms |
| 20,000 stuck on a full fleet, 1,024 shapes | 9.50 s | 42.8 ms |
| 20,000 stuck, each a different shape inside every limit (the worst case) | 12.50 s | 12.57 s |
| `schedule_pending_place_500`: 500 tasks placed on 500 nodes | 18.2 ms | 18.2 ms |

What a stuck pass costs now is mostly its log lines. The other bench rows are unchanged, except
`cron_expr_matches`, 18.46 to 19.11 ns, whose source did not change: 1.4.5 with the new code compiled
in and never called runs it at 19.04 ns, so it is where the code sits, not what it does
([benchmarks](docs/benchmarks.md#v146--a-pass-that-skips-what-fits-nowhere)).

### Not changed — every decision

- **A differential against real 1.4.5 binaries**, both built from the same harness: 3,000 seeded
  scenarios of four passes each and 16 probes, printing every decision and score, every log line and
  every node's state. 2,332,935 lines, 110,874 of them decisions, identical. It is not vacuous: at 300
  seeds each of 15 planted mistakes made it differ, among them dropping any one field from the shape,
  `<=` for `<` on any limit, and ignoring growth in any one of cpu, memory, disk or devices.
- **What is still O(placed × nodes):** a task that is placed still walks every node for its best fit,
  and so does each stuck shape the first time it is seen inside the limits, up to 512 a pass.
- `task_scheduler_schedule_pending` uses 8 KiB more stack, for the record. Cyrius threads get 2 MiB.

### Tests

- **The record itself:** which fields make a shape, 0 and -0, NaN, where shapes start and that every
  field moves it, limits taken from each of 32 nodes in turn and lifted by a NaN node, filling to half
  and stopping, two shapes sharing a start, and a probe that wraps past the last slot.
- **What counts as growth:** taking only cores, memory, disk or a device does not; each of the five
  ways setters can give capacity back does.
- **A pass that skips soundly:** a neighbour of a refused shape in each of five fields is placed; each
  way capacity can grow mid-pass, through the record and through a limit, lets the same shape in after;
  1,200 stuck tasks of 600 shapes are all refused and logged; a refused shape is tried again next pass.
- **Two benchmark rows:** `schedule_pending_stuck_2000` and `schedule_pending_place_500`.
- **Whole-source mutation**, run locally: 1,322 mutants, 1,155 killed, 159 survive, 8 do not compile.
  The first run left 16 new survivors in the new code; tests now kill 9 of them. The other 7
  are read and accepted: two `>=` swaps in a running maximum, a loop bound one past the node table
  (five of those were already accepted), a skipped `knowing = 1`, which only makes every walk rebuild
  the record, and three returns nothing reads. One mutant was killed only on a retry once; 180
  targeted reruns killed it every time.

### Not verified

- **No consumer was rebuilt.** kavach, daimon and stiva are still on 1.1.x.

## [1.4.5] — 2026-11-02

**Limits that limit.** A document is refused before parsing past a byte limit, and the parse is refused
past ten times its size, so restore's memory is bounded whatever the text looks like. Writers refuse
instead of exiting, the derived leaf types gain readers that refuse, and every constructor now settles
the domain restore reads. **1,322 tests**, up 90. The toolchain, deps and wire format are unchanged.
**⚠ A few calls answer differently:** see *Changed* below.

### Added — what a document may cost ([ADR-0014](docs/adr/0014-what-a-document-may-cost.md))

`SAMAY_JSON_MAX_ITEMS` was checked after the parse, and bayan's tree costs far more than the text it
came from. Measured, in heap bytes per byte of input:

| Document | Tree per byte |
|---|---|
| What samay writes: tasks, nodes, GPU nodes, cron entries | 4.9 to 5.9 |
| The worst samay writes: one-letter names, zeroed numbers | 7.2 |
| `[[],[],…]` | 65 |
| `[[[…]]]` nested 120 deep, repeated | 88 |

- **`SAMAY_JSON_MAX_BYTES` = 128 MiB**, checked before the parse. 100,000 tasks and 100,000 nodes, both
  item limits at once, write 73 MB.
- **`SAMAY_JSON_MAX_EXPANSION` = 10.** The tree is built through an allocator that counts, and a parse
  past ten times its input plus 4 KiB is refused, whatever bayan returned.
- **A key samay does not read counts too.** It had no limit at all.
- Both are `var`s, like the item limit, so a consumer can lower them.

| 10 MB of `[[[…]]]` | 1.4.4 | 1.4.5 |
|---|---|---|
| Peak memory | 868 MiB | 126 MiB |
| Time to refuse | 0.9 s | 0.1 s |

### Fixed — a writer exited the process instead of refusing

`bayan_json_v_build` exits past `ALLOC_MAX` (2 GiB), so a snapshot within the item limit could kill
its writer. Every `*_to_json_str` now builds through a budget of six times the byte limit, and answers
0 with a log line for text past the limit, as the container writers already did past the item limit.
A real out of memory still panics ([ADR-0009](docs/adr/0009-oom-policy.md)).

### Added — leaf readers that refuse

The five `#derive(Serialize)` types decode through code the compiler emits, and it cannot refuse: `{}`
gave a `SchedulingDecision` of null Strs, and writing it back segfaulted (exit 139, checked on 1.4.4).
`resource_req_from_json_str`, `cron_expr_from_json_str`, `scheduling_decision_from_json_str`,
`preemption_action_from_json_str` and `scheduler_stats_from_json_str` read the same text, require every
field the derive writes, and answer 0 for one missing or of the wrong type. The derive's own decoders
stay, unchecked.

### Fixed — constructors and restore disagreed ([ADR-0005](docs/adr/0005-restore-input-validation.md))

| Value | Constructor through 1.4.4 | Restore | Now, both |
|---|---|---|---|
| Node cores past 1e18 | kept | 0 | stop at 1e18, as a requirement's do |
| Node cores NaN | kept, written as `null` | node dropped | 0 |
| Node cores, memory or disk negative | kept | 0 | 0 |
| Node id empty | registered | record dropped | `register_node` answers 1, logs, registers nothing |
| Training method samay does not know | kept: "unknown", GPU or TPU | LoRA: GPU only | kept |
| Missed-schedule policy not `CRON_SKIP` | kept | `CRON_CATCHUP` | `CRON_CATCHUP`, as it already acted |
| `network` not 0 or 1 | kept | 1 | 1 |

Each now comes back from a round trip byte for byte.

### Changed — what answers differently

- **`task_scheduler_register_node` answers 1 for an empty id**, and registers nothing. It answered 0
  for everything. daimon's node route already answers 400 for an empty id before it gets here.
- **Every `*_to_json_str` can answer 0**, past the byte limit. Through 1.4.4 only the three container
  writers could, past the item limit.
- **Restore refuses a document past 128 MiB, or one whose parse passes ten times its size.**
- **`node_capacity_new`, `cron_entry_new` and `resource_req_new` settle their values** as the table
  above says. A requirement built with `network` 5 now writes 1.
- **An unknown training method survives a restore.**

### Performance

1.4.4 against 1.4.5, interleaved on one pinned CPU, five runs each. One indirect call per tree
allocation costs 1.4 to 2.9%. Peak memory is unchanged.

| | 1.4.4 | 1.4.5 |
|---|---|---|
| Restore, 100,000 tasks (52 MB) | 2.20 s | 2.25 s |
| Restore, 100,000 nodes (21 MB) | 1.02 s | 1.03 s |
| Restore, 100,000 cron entries (44 MB) | 1.92 s | 1.97 s |
| Write, 100,000 tasks | 1.91 s | 1.95 s |

### Tests

- **The byte limit at its exact byte**, for readers and for a writer, and the budget path past it.
  Every writer refuses at 10 bytes.
- **The expansion limit:** 3 KB of empty arrays is refused, a real snapshot is refused at 5 times and
  read at 8, and the worst shape samay writes reads back at 8.
- **The budget allocator:** its boundary, a request past `ALLOC_MAX`, and its unused entries.
- **The leaf readers:** each reads the derive's text, and refuses seven shapeless documents and a
  missing or wrong-typed field.
- **Round trips byte for byte** for each row of the constructor table, and `register_node` refusing an
  empty id.
- **Whole-source mutation**, run locally: 1,244 mutants, 1,084 killed, 152 survive, 8 do not compile.
  It found three checks in the new leaf readers that no test reached, now tested. The six new
  survivors are read and accepted: two stores of zero into fresh memory, three log helpers' returns
  that nothing reads, and a request of exactly 2 GiB, too large to make in the suite. Two runs on
  different seeds agree.
- **Restore and write against 1.4.4, byte for byte**, over 12 documents including the three real
  old-release snapshots in `tests/fixtures/`: identical.

### Not verified

- **No consumer was rebuilt.** kavach, daimon and stiva are still on 1.1.x. daimon's node route was
  read, not run: it refuses an empty id itself.

## [1.4.4] — 2026-11-01

**Standing gates: what was checked by hand now fails the build, and `src/` did not change.** CI runs
the fuzz harness, the suite on aarch64 and in bounds-checked mode, the README example, the examples,
and a build on the toolchain floor, which is now known: **cyrius 6.7.10**. Whole-source mutation runs
locally before a release, never in CI. Every gate was shown to fail on a planted defect. **1,232 tests**, up 8. The toolchain, deps
and wire format are unchanged, and the bundle differs from 1.4.3 only in its version line.

### Added — CI ([`ci.yml`](.github/workflows/ci.yml))

A check that has never failed proves nothing, so each was run against a defect put there on purpose.

| Gate | Planted defect | Result |
|---|---|---|
| `cyrius fuzz tests/samay.fcyr` | a release that overflows | exit 1, "disk below zero at round 1081" |
| | no settling on restore | exit 1, "idle node short of disk at round 21" |
| | a crash | exit 1 |
| `cyrius test --bounds` | a write past a fixed array | exit 134 with a message. Without the flag it writes anyway |
| `cyrius test --aarch64` | a failing assertion | exit 1, from a real ARM ELF under qemu |
| `scripts/check-readme.sh` | a compile break, a wrong outcome | exit 1 for each |
| `docs/examples/*.cyr` | a wrong expectation | exit 1 |
| `scripts/check-floor.sh` | cyrius 6.7.9 | exit 1. 6.7.10 passes |

The fmt loop now also covers `tests/*.fcyr` and `docs/examples/*.cyr`. The new jobs `aarch64` and
`floor` read their versions from `cyrius.cyml`, so no version lives in the YAML.

### Added — a toolchain floor

`cyrius.cyml` now has `cyrius_floor = "6.7.10"`, and the floor job builds and tests on it. The figure
came from building every toolchain against the pinned deps, from an empty `lib/`:

| cyrius | Result |
|---|---|
| 6.7.10, 6.7.11, 6.7.12, 6.7.18 | builds, and the suite passes |
| 6.7.5 to 6.7.9 | `str_builder_add_json_cstr` undefined, reachable from the library. 6.7.8 and below also lack `f64_parse_n` |
| 6.7.3, 6.7.4 | `lib/bayan-json.cyr:1227:10: expected '=', got '{'` |
| 6.7.0 and below | `lib/bayan-json.cyr:535:7: expected '=', got identifier 'JSON_PAIR_SIZE'` |

The floor is for the pinned deps. `dist/samay.cyr` alone still compiles against a consumer's older
deps, as daimon's does on 6.6.6, but that is not gated.

### Added — whole-source mutation, run locally

`scripts/mutate.py` breaks `src/` one line at a time and runs the suite on each.
`scripts/mutation-baseline.txt` lists the survivors already read and accepted, and a survivor not on
that list fails the run: with seven uuid assertions removed it exits 1 and names the survivors. A run
takes about 13 minutes on 12 workers and about 45 on a CI runner, so it runs locally before tagging,
never in CI. `--file` runs one module in seconds to minutes. Of 1,184 mutants, 8 do not compile and
149 survive, all read and accepted. Two full runs on different seeds found the same 149.

A kill can depend on the per-process hash seed, and that cannot be pinned from outside `lib/`. So a
survivor gets two more runs, one kill counts, and a kill that needed a retry is printed by name.

### Fixed — four tests that passed by luck

Comparing whole mutation runs found four mutants that came and went. Each was caught by a test
resting on the hash seed or on where random uuids sorted, so the line it guarded was only sometimes
guarded, and a baseline would have failed runs at random.

| Mutant | Survived before | After | The gap |
|---|---|---|---|
| Preemption's priority `<` as `<=` | 1 of 2 | 0 of 12 | three tasks are few enough for table order to land on the answer |
| Best-fit's tie-break `==` as `!=` | 2 of 16 | 0 of 16 | with two equal nodes, ADR-0004's tie-break could go and the table sometimes picked the same node |
| `_settle_node` keeping a snapshot's own CPU bits, deleted | 8 of 20 | 0 of 20 | whether the sums differed rested on where uuids sorted |
| `_settle_capacity` walking every other slot | 11 of 20 | 0 of 20 | one task with a lost reservation sat on an even slot half the time |

Those tests now use 32 entries or a planted value. No mutant here found a bug in `src/`. Several
ghost holds in a row gained a test too, which kills a skip-loop mutant that had survived 1.4.3.

### Added — docs

- **`docs/examples/placement.cyr` and `cron.cyr`** run under `cyrius run`, and exit non-zero if the
  behaviour they show breaks.
- **[`migrating-to-1.4.md`](docs/guides/migrating-to-1.4.md)** tells a consumer on 1.1.x what moved:
  the steps to take first, accelerators queueing, each call that answers differently, what no longer
  needs doing, and a note per consumer.

### Removed

- **`lib/hashmap_fast.cyr`**, and its lock line. Nothing used it and it was outside the declared
  footprint. `cyrius deps` does not bring it back, and `cyrius lib sync` would.

### Changed — tidying

- `CLAUDE.md`'s gate list matches CI, and says when to run mutation by hand.
- Stale kavach and daimon version stamps are gone from `overview.md` and `state.md`. ADR-0009's
  claim that daimon ignored the `Err` tag is now past tense.
- The vendoring comment in `cyrius.cyml` names `cyrius deps`. CI's comment that a bare
  `cyrius fmt --check` exits 0 is gone: the current toolchain exits 1 on a bare `fmt` or `lint`.

### Not verified

- **The new CI jobs have not run on a real runner.** Each step was run locally. `aarch64` depends on
  `qemu-user` from apt.
- **No consumer was rebuilt.** The bundle's code is unchanged, so this is the same answer as 1.4.3:
  stiva's full suite cannot run on its pin, and kavach and daimon are still on 1.1.x.

## [1.4.3] — 2026-11-01

**A P(-1) sweep, the first since 1.0.3: accelerators are now actually reserved, restore checks its
nodes against its tasks, and a long-running scheduler stopped growing.** Four independent audits ran
the code rather than reading it, alongside whole-source mutation and the project's first real fuzz
harness. **1,224 tests**, up 360, and now also run on aarch64 and in bounds-checked mode. The
toolchain, deps and wire format are unchanged. **⚠ Placement changes for anyone using accelerators.**

### Fixed — accelerators were never reserved ([ADR-0013](docs/adr/0013-accelerators-are-reserved.md))

The most serious finding, on the happy path. `can_fit` asked whether a device existed, and nothing
recorded that it had been taken, so **one GPU went to four tasks**, and an 8-chip TPU pod to three
tasks that each needed all 8. Every figure on record used `REQ_NONE`, which never reaches a device.

- **A task now takes a whole device, or its chips of a TPU pod**, and holds it until it finishes.
- **Each reservation records which device it took**, because undoing a pick by requirement type can
  free the wrong device.
- **Nothing is added to the wire.** Reservations already say who holds what, so restore rebuilds this
  from them, and snapshots from any earlier release work.
- **⚠ Tasks that shared a device now queue.** There is no way to ask for sharing yet.

`task_scheduler_preempt_if_needed` compared priorities and nothing else. It would stop work for a
task that already fitted, could never run, or had finished, and for an Emergency task needing a GPU
it stopped the cheapest job anywhere while the GPU's holder ran on, round after round. It now answers
only for a queued task that fits nowhere, and only names a victim whose node would then fit it. One
victim has to be enough, which also ends a livelock where the same task was stopped every round.

### Fixed — restore trusted what it read

- **A real 1.0.2 snapshot stranded capacity for good.** 1.0.2 only released on cancel, so its nodes
  show capacity held by tasks long finished. The tasks are the record of who holds what, so restore now
  replays them over each node. A node that agrees keeps its exact bits, so a good snapshot is byte
  identical. One that does not is rebuilt, with a log line. The same check settles a double claim that
  sold 12 cores on an 8-core node, capacity nothing holds, and reservations the node never charged.
- **An unknown accelerator requirement restored as "none"**, so GPU work landed on a CPU node. It is
  now kept, nothing satisfies it, and the task waits.
- **Wrong types read as zero.** `"cpu_cores":"8"` restored as no cores, `"status":"running"` as
  QUEUED, `"enabled":true` as off, and a `tasks` object keyed by id as an empty scheduler reporting
  success. Every field and collection is now checked, and a wrong one rejects its record or the
  snapshot. JSON `true` and `false` are read as flags. A nullable Str of the wrong type still reads as
  None, as ADR-0010 recorded.
- **A cron expression must have all five masks.** A missing one matched nothing, silently.
- **Two records under one id now refuse the snapshot**, and a node past the profile limit refuses its
  scheduler instead of vanishing. Any record dropped is now counted in the log.
- **A task could get easier to place through a snapshot.** A requirement past 1e18 cores read back as
  0. It now stays one no node can meet.
- **Restored objects own their Strs**, so a tree parsed on an arena can be reset.
- **`*_from_json_str(0)` no longer crashes**, so a refused write can be fed straight back.

### Fixed — capacity

- **Releasing a huge reservation wrapped negative**, leaving a node with
  `mem=-9223372036854767717`. The fuzz harness found this within seconds of first running.
- **Re-registering a node id wiped its reservations**, so the same capacity was sold twice. daimon's
  `POST /v1/scheduler/nodes` reaches this. What the node's tasks hold now carries over.
- **An idle node could stop one bit short of full**, because f64 sums round, and that bit refused a
  whole-node task forever. An idle node is now exactly full, and `can_fit` has a margin of 1e-9 of a
  core, so requests that sum to the node all fit.
- **Negative and NaN requirements ran capacity backwards.** `resource_req_new` now applies the domain
  restore always did.
- **A task keeps its own copy of its requirement**, so a caller reusing a `ResourceReq` cannot change
  what release returns.
- **A requested node in a reused buffer became the reservation's key**, losing that capacity when the
  buffer changed. `training_job_template_new` and `ScheduledTask_set_node_preference` now own theirs.
- **Submitting an id already present orphaned its reservation.** It now returns `Err(1)`.
- **`scheduled_task_transition` now stamps `started_at` and `completed_at`**, so stats have something
  to average. Nothing stamped `started_at` before: a consumer had to.

### Fixed — a long-lived process

`alloc()` never frees, and every pass copied every task the scheduler had ever held.

| per call | 1.4.2 | 1.4.3 |
|---|---:|---:|
| idle `schedule_pending` | 760 B | 152 B |
| the same, with 1,000 finished tasks | 33,016 B | 152 B |
| the same, with 100 stuck tasks | 37,336 B | 160 B |
| quiet `check_due_at`, 100 entries | 2,118 B | 174 B |

At one pass a second, 1,000 finished tasks cost 2.7 GB a day, on a scheduler with nothing to do. What
remains is the vec the caller receives.

### Fixed — cron

The parser, matcher, counter and burst budget came back clean: 1.2M expressions and 36M instants
against an independent reference, and 24M tasks through the budget with no loss or double-fire.
These are all at the edges ([ADR-0006](docs/adr/0006-cron-expression-model.md)).

- **`cron_scheduler_add` keyed the table on the caller's Str**, so names read through a reused buffer
  broke the map.
- **Editing an entry re-fired the current minute and forgot what it owed**, silently. A replaced entry
  now keeps its watermark.
- **One bad clock reading stopped every entry until real time caught up.** Following Vixie, a step back
  of up to 3 hours waits, and a larger one starts again from now (`CRON_CLOCK_RESET_SECS`).
- **Disabling an entry gave up what it owed with no log line.** It now says how many.
- **A single late fire logged nothing**, which is all a daily entry ever does. On-time occurrences are
  no longer counted as missed.
- **Logs past the window were wrong by half.** 1.4.1 said they gave the true figure; a count covers
  the window, and now says so. The clamp line no longer claims occurrences were dropped when none
  existed.
- **`cron_expr_next_after` answered -1 for schedules decades off**, the same answer as never. It now
  searches the full 400-year calendar cycle, and -1 means never.
- **Smaller:** `enabled=2` was dormant until a restore normalised it, an epoch-zero clock fired on
  every call, and a long entry name pushed the count off the log line.

### Changed

- **`samay_init()` now does nothing.** The chrono race it worked around was fixed upstream in cyrius
  6.5.37, and samay stopped reading that table in 1.4.1. It stays because it is public.
- **Hash seeding (audit F4) shipped upstream in cyrius 6.5.39.** samay was already unaffected.
- **`cron_task_template_new` clamps priority** and `training_job_template_new` clamps negative times,
  matching restore.
- **The README no longer claims deadline-aware scheduling.** A deadline is stored and nothing reads
  it.

### Not fixed

On the [roadmap](docs/development/roadmap.md), with the evidence. Restore's item limits bound neither
memory nor bytes, so 30 MB of hostile JSON can reach 1.9 GB. A writer past bayan's 2 GiB limit exits
instead of refusing. A pass is O(pending × nodes). Deadlines and `network` do nothing, a task cannot
use part of a GPU or several, and SCHEDULED tasks cannot be preempted. The stats labels are unchanged.

### Consumers

- **No source change is needed**, and `dist/samay.deps` is unchanged.
- **⚠ Accelerator tasks that shared a device will now queue.** daimon's `gpu_available` nodes have one
  GPU, so one task at a time.
- **daimon's 56 scheduler tests and 40 main tests pass against 1.4.3** on its own 6.6.6 pin. stiva's
  real `cron_due_at` passes on this tree. stiva's full suite still cannot run, and kavach was not rerun:
  it reads `ResourceReq` fields only.

### Tests

- **Whole-source mutation, a first for this project.** 1.4.2 survived 217 of 892 mutants, 24%, in
  places that mattered: `task_scheduler_stats` was nearly untested, disk could be dropped from
  placement, and five snapshot fields could vanish from the writer. 1.4.3 survives 151 of 1,176, 13%.
  All 151 were read: 111 cannot change behaviour, and the rest are boundaries that give the same answer,
  ignored returns, or a sort that only affects low-order float bits.
- **`tests/samay.fcyr` is real.** It was the scaffold stub: it called nothing and printed PASS. It now
  restores mutated snapshots and drives each through a working life, checking capacity invariants.
- **A test audit read every assertion** against an authority other than the code. None pinned a wrong
  cron value. Several could not fail, and are fixed: the sort gate shared a string compare with the code
  it checked, the matcher's reference shared `_cron_dow`, "reverse-sorted" input was shuffled by the
  hashmap first, and "no double release" could not see a second release.
- **The first runs on aarch64 and in bounds-checked mode.** Both pass. Neither is in CI.
- **The oracle-ported preemption tests were rewritten**: they pinned priority-only behaviour on a
  cluster with no nodes.

### Performance

1.4.2 against 1.4.3, both on cyrius 6.7.18, interleaved, shuffled and pinned to one CPU. The suite
rows ran 60 rounds, the others 30. Rows this release does not touch stayed within 1%. Medians:

| row | 1.4.2 | 1.4.3 | Δ | p |
|---|---:|---:|---:|---:|
| `priority_from_numeric` | 4.51 ns | 4.52 ns | +0.2% | 0.71 |
| `samay_uuid_v4` | 656.0 ns | 657.0 ns | +0.2% | 0.57 |
| `cron_count_window` | 24.19 µs | 24.21 µs | +0.1% | 0.04 |
| `cron_expr_matches` | 18.61 ns | 18.71 ns | +0.5% | <0.01 |
| `scheduled_task_to_jsonv` | 2.49 µs | 2.47 µs | −0.7% | <0.01 |
| `cron_entry_to_jsonv` | 2.59 µs | 2.58 µs | 0.0% | 0.71 |
| `scheduled_task_new` | 2.30 µs | 2.36 µs | +2.5% | <0.01 |
| `node_can_fit` | 12.61 ns | 15.86 ns | **+25.8%** | <0.01 |
| `node_can_fit_gpu` | 103.0 ns | 167.0 ns | **+62.1%** | <0.01 |
| `best_fit_tpu_100_nodes` | 11.68 µs | 13.72 µs | **+17.5%** | <0.01 |
| `pending_tasks_2000` | 365.8 µs | 341.7 µs | −6.6% | <0.01 |
| an idle pass (scratch) | 303 ns | 277 ns | −8.6% | <0.01 |
| a check, nothing fires, per entry (scratch) | 455.5 ns | 484.5 ns | +6.4% | <0.01 |
| a check, all fire, per entry (scratch) | 3.03 µs | 3.12 µs | +3.0% | <0.01 |
| snapshot write, 200 tasks (scratch) | 3.41 ms | 3.42 ms | +0.1% | 0.02 |
| snapshot restore, 200 tasks (scratch) | 3.25 ms | 3.60 ms | **+10.5%** | <0.01 |

The slower rows are the price of the fixes: `node_can_fit` adds the margin, the accelerator rows check
what is free, and restore checks types and settles capacity. The `best_fit` figure for 1.4.2 includes
the `map_values` copy it made then. These are the first accelerator figures this project has had.

### Verified

- **Real binaries against 1.4.2.** Writers are byte-identical over 90,000 documents, 150 consistent
  random snapshots rewrite byte-identically, and so do the 1.0.4 and 1.2.2 fixtures. 1,400 cron traces
  and 2.6M fires match, apart from 20 traces that each hit the new clock re-anchor, and none unexplained.
- **The auditors' reproducers** were rerun against the fixes, and report the right answers.
- CI's steps, run locally on 6.7.18: build, 1,224/1,224 tests, fmt and lint over `src/` and `tests/`,
  every public function called by a test, every allocation guarded (ADR-0009), `dist/` in sync
  (3,353 lines), and the benchmarks. `cyrius coverage --min 100` passes, 82/82.
- No symbol collisions: none of samay's 188 functions or 10 variables is defined in the vendored `lib/`.
- The README example compiles and gives `decisions=1`.

### Docs

- **The roadmap is rebuilt**: completed history is gone, and it now holds the gaps this sweep found.
- **Two "trigger-gated" items had already fired**, and aarch64 never needed a trigger.
- **About 30 false claims are corrected**, in the README, guides, ADRs and comments. CLAUDE.md still
  says `Ok`/`Err` allocate and that a bare `cyrius fmt --check` passes silently; both are on the roadmap
  for the owner to change.

## [1.4.2] — 2026-11-01

**Writing a snapshot is 21 to 36% faster, and not one byte of it changed.** This is the last pinned
repair on the roadmap. **864 tests**, up 12. The toolchain, deps and wire format are unchanged.

### Changed — nested leaves are built directly

Through 1.4.1, `_rr_node` and `_ce_node` printed a `ResourceReq` or `CronExpr` with its `#derive` codec
and parsed the text straight back into a tree. They now build the tree field by field, as the read
side has done since 1.0.3.

| write | 1.4.1 | 1.4.2 | Δ |
|---|---:|---:|---:|
| snapshot of 200 tasks and 8 nodes | 4.32 ms | 3.43 ms | **−20.8%** |
| snapshot of 200 cron entries | 4.85 ms | 3.12 ms | **−35.7%** |
| one `scheduled_task_to_jsonv` | 6.39 µs, 2,320 B | 2.48 µs, 1,872 B | −61.2% |
| one `cron_entry_to_jsonv` | 10.64 µs, 2,904 B | 2.58 µs, 1,976 B | −75.8% |

- **The snapshot rows are the ones a caller feels.** Most of a write goes on `bayan_json_v_build`
  emitting text, which this release does not touch. A node's accelerator profiles still go through
  ai-hwaccel's codec and a parse, because that codec is the dep's.
- **The bridge was costlier than the roadmap said.** It measured 3.14 µs on 6.5.36, and 5.1 µs per
  requirement here on 6.7.18 with bayan 1.11.1. Why it grew was not measured.
- **The derive stays.** It is public, and daimon calls one. That leaves two writers of each shape, so
  the corpus below is permanent: a field added to a struct reaches the derive by itself, and the
  suite fails until it reaches `_rr_node` or `_ce_node` too.

### One difference, in the tree only

For a non-finite `cpu_cores`, `*_to_jsonv` now holds a float node where it held a JSON null. The
built bytes are the same `null`, and reading either back gives 0 cores. Restore refuses such a value,
so it can only come from a caller's own `resource_req_new`.

### Consumers

- **No source change is needed.** `dist/samay.deps` is unchanged.
- **None of daimon, kavach or stiva reaches this code.** The one samay JSON call among them is daimon's
  `SchedulingDecision_to_json`, a derive this release leaves alone.
- **daimon's 56 scheduler tests and 40 main tests pass against 1.4.2**, in a scratch copy on its own
  6.6.6 pin.

### Tests

- **The roadmap's entry gate, kept in the suite.** 2,022 `ResourceReq` and 2,020 `CronExpr` values
  must match both the derive and the old bridge byte for byte. They include 1/3, 0.1, 7/9, both zeros,
  NaN, both infinities, denormals, the ends of the f64 range, i64 min and max, and random bit
  patterns. The gate was written first and passed on the old bridge, so it is a real baseline.
- **Four new tests, 12 assertions.** They also cover the tree's node types and a fixed nested document.
- **All 23 mutations of this work are caught**: every field dropped, keys swapped or misspelled, a
  wrong accessor, an extra field, and a float written as an integer. One writes non-finite values
  through `_f64_is_finite`, which looks right and would turn a legal `1e+21` into `null`.
- **`tests/samay.bcyr` gains `scheduled_task_to_jsonv` and `cron_entry_to_jsonv`.**

### Performance

1.4.1 against 1.4.2, both on cyrius 6.7.18, interleaved, shuffled and pinned to one CPU. The suite
rows ran 60 rounds, the snapshot rows 30. The rows this release does not touch stayed within 1.3%.
Medians:

| row | 1.4.1 | 1.4.2 | Δ | p |
|---|---:|---:|---:|---:|
| `node_can_fit` | 12.58 ns | 12.58 ns | 0.0% | 0.73 |
| `priority_from_numeric` | 4.50 ns | 4.51 ns | +0.1% | 0.71 |
| `samay_uuid_v4` | 663.5 ns | 655.0 ns | −1.3% | <0.01 |
| `scheduled_task_new` | 2.30 µs | 2.30 µs | +0.3% | <0.01 |
| `cron_expr_matches` | 18.53 ns | 18.54 ns | 0.0% | 0.85 |
| `pending_tasks_2000` | 366.9 µs | 369.5 µs | +0.7% | 0.45 |
| `cron_count_window` | 24.12 µs | 24.12 µs | 0.0% | 0.39 |
| `scheduled_task_to_jsonv` | 6.39 µs | 2.48 µs | **−61.2%** | <0.01 |
| `cron_entry_to_jsonv` | 10.64 µs | 2.58 µs | **−75.8%** | <0.01 |
| snapshot, 200 tasks (scratch) | 4.32 ms | 3.43 ms | **−20.8%** | <0.01 |
| snapshot, 200 cron entries (scratch) | 4.85 ms | 3.12 ms | **−35.7%** | <0.01 |

### Verified

- **Real binaries, byte for byte.** Against 1.4.1 built from its tag: 120,000 documents from extreme
  structs built through the API, and 200 random snapshots, 48,000 requirements and 23.5 MB, taken
  through a full restore and rewrite. There is no difference in any of them. A one-field mutation
  trips the same compare at byte 221, so it can fail.
- **Old readers.** The bytes match 1.4.1's, so what reads a 1.4.1 snapshot reads a 1.4.2 one.
- CI's steps, run locally on 6.7.18: build, 864/864 tests, fmt and lint over `src/` and `tests/`,
  every public function called by a test, every allocation guarded (ADR-0009), `dist/` in sync
  (2,691 lines), and the benchmarks. `cyrius coverage --min 100` passes, 82/82.
- No symbol collisions, and no new functions in `src/`.

### Docs

- **Nothing on the roadmap is version-pinned now.** What remains is trigger-gated.

## [1.4.1] — 2026-11-01

**A check after a long outage takes microseconds per entry, its counts are exact, and a catch-up
burst can no longer land all at once** ([ADR-0012](docs/adr/0012-cron-burst-budget.md)). This closes
audit findings F8 and F9. **852 tests**, up 48. The toolchain, deps and wire format are unchanged.

### Fixed — a stale cron entry cost up to 26 ms and 4.8 MB

The roadmap said v1.0.3 removed the heap growth here. It removed it on a miss only: a matching minute
still reached `epoch_to_date`, which allocates 48 bytes that are never freed. So 100 stale `* * * * *`
entries burned 480 MB in one check.

`cron_expr_matches` now allocates nothing, on a hit or a miss, and `_cron_count_due` steps by UTC day
instead of by minute.

| one check | 1.4.0 | 1.4.1 |
|---|---:|---:|
| one `0 0 1 1 *` entry, a full window behind | 3.1 ms, 18.5 KB | 29 µs, 960 B |
| one `* * * * *` entry, a full window behind | 26 ms, 4.8 MB | 30 µs, 970 B |
| 100,000 stale SKIP entries | about 43 min, 480 GB (extrapolated) | 3.1 s, 93 MB |

Each figure includes firing the entry's task and writing its log lines. All were measured at 12:34,
because midnight has no partial days and flatters the count: about 19 µs per entry there.

### Changed — the due count is exact

Through 1.4.0 the count stopped at 100,000, so the logs said `>=`. It no longer stops: `fired 1000 of
527041` replaces `fired 1000 of >= 100000`. `CRON_MAX_COUNT` is removed, and no consumer read it.

### Added — `CRON_BURST_BUDGET`

A CRON_CATCHUP entry can fire 1,000 tasks, so 100 stale entries still created 100,000 tasks in one
check. A check now limits bursts to `CRON_BURST_BUDGET` (10,000) tasks.

- **A held entry loses nothing.** It fires no task and keeps its watermark, so its whole debt stays
  due. The check logs one line saying how many it held.
- **A single fire is never held and never spends the budget.** SKIP entries, on-time entries and
  first evaluations are all exempt, so no schedule that is on time can be delayed, however large.
- **Oldest watermark goes first, then name**, so held entries run next and none can starve. The
  watermarks are the queue, so there is nothing new on the wire and a snapshot carries the backlog.
- **To clear a backlog sooner, call again at the same `now_ns`** until a check returns nothing.
- **⚠ If you store `last_fired` yourself, read it back from the entries.** Writing `now` over a held
  entry deletes what it owed.

100 hourly entries after a 30-day outage owe 72,000 tasks. 1.4.0 fired them in one 223 ms, 37 MB
check. 1.4.1 fires the same 72,000 over 8 checks of 24 ms and 4 MB.

The audit's scan budget and SKIP early exit are not built: with the scan gone, they would limit
nothing.

### Changed — `samay_init()` is no longer needed by samay

Cron evaluation was the only way samay reached the race in chrono's month table
([ADR-0008](docs/adr/0008-threading-contract.md)). `samay_init()` stays, and now matters only if your
own threads call chrono.

### Costs

- **A check that fires nothing costs 70 ns more per entry**, 387 ns to 458 ns, or +18%. That is
  0.07 ms per check at 1,000 entries.
- **`cron_expr_matches` costs 4.6 ns more on a day-of-week miss**, 13.9 ns to 18.5 ns. The suite's row
  measures that path, so it reads +33%. A real match went from 271 ns to 44 ns.
- **While watermarks differ, tasks come back oldest debt first, not by name.**
- **A held CATCHUP entry can pass `CRON_CATCHUP_CAP` while it waits**, so some occurrences are capped
  that would have fitted. The cap's log line reports it.
- **Each held entry is recounted per check**, about 25 µs: 2.6 s per check if 100,000 are held at
  once.

### Consumers

- **No source change is needed.** `dist/samay.deps` is unchanged.
- **stiva is the one real caller of this code**, which the docs had missed. It runs CRON_SKIP only and
  stores `now` as every job's watermark, so a hold would lose a job silently. That is why a single
  fire is exempt. stiva's real `cron_due_at`, copied unchanged onto this tree, passes its own
  assertions, and a fleet of 20,000 overdue jobs fires in full on two checks running. samay's own
  dependencies no longer load on stiva's 6.6.10 pin, so its full suite was not run against this
  release.
- **daimon's 56 scheduler tests and 40 main tests pass against 1.4.1**, in a scratch copy on its own
  6.6.6 pin.

### Tests

- **Thirteen new tests, 48 assertions net.** `test_cron_count_exact` replaces
  `test_cron_count_capped_flag`, which pinned the floor this release removes.
- **Every day for 438 years** against `epoch_to_date`, which covers each leap rule.
- **3,000 random windows** against a minute-by-minute walk, biased to day boundaries.
- **The first tests of samay's log lines**, through a sakshi emit hook: what a check holds, the exact
  counts, and that a held entry repeats nothing.
- **All 37 mutations of this work are caught.** The first run missed one, single fires spending the
  budget, because the exemption test ran bursts first. It now covers both orders.
- **`tests/samay.bcyr` gains `cron_count_window`.**

### Performance

1.4.0 against 1.4.1, both on cyrius 6.7.18, interleaved, shuffled and pinned to one CPU. The suite
rows ran 60 rounds, the scratch rows 30. The four rows this release does not touch stayed within
0.2%. Medians:

| row | 1.4.0 | 1.4.1 | Δ | p |
|---|---:|---:|---:|---:|
| `node_can_fit` | 12.44 ns | 12.46 ns | +0.2% | 0.06 |
| `priority_from_numeric` | 4.30 ns | 4.30 ns | 0.0% | 0.95 |
| `samay_uuid_v4` | 660.0 ns | 660.5 ns | +0.1% | 0.12 |
| `scheduled_task_new` | 2.32 µs | 2.32 µs | +0.1% | 0.18 |
| `cron_expr_matches` | 13.94 ns | 18.50 ns | **+32.8%** | <0.01 |
| `pending_tasks_2000` | 371.1 µs | 378.6 µs | +2.0% | <0.01 |
| `cron_count_window` | 27.1 ms | 24.4 µs | **−99.9%** | <0.01 |
| a real match, `* * * * *` (scratch) | 270.5 ns | 43.8 ns | **−83.8%** | <0.01 |
| a check that fires nothing, per entry (scratch) | 387.0 ns | 457.5 ns | **+18.2%** | <0.01 |
| a check where all fire, per entry (scratch) | 3.21 µs | 3.08 µs | −4.1% | <0.01 |

`pending_tasks_2000` runs no code this release changed, so its 2% is probably code layout. That was
not proven. The 1.4.0 arm ran `cron_count_window` 20 times, not 1,000, because that many full scans
would have taken 27 s and 4.8 GB each round.

### Verified

- **Real binaries.** 3,000 random schedules against 1.4.0, 5.45M fires, with clock steps backward and
  gaps past the window. All fire the same tasks, and every log line matches apart from counts past
  the old 100,000 stop. Where watermarks tie, the output is byte-identical.
- **The roadmap's entry gate**: [ADR-0012](docs/adr/0012-cron-burst-budget.md) settles the exhaustion
  rule.
- **The README's example now compiles.** It claims to be compiled and run before each release, but it
  called `result_unwrap` with one argument, which stopped working when the stdlib's `result_unwrap`
  began taking both halves. It now gives `decisions=1`, as stated.
- CI's steps, run locally on 6.7.18: build, 852/852 tests, fmt and lint over `src/` and `tests/`,
  every public function called by a test, every allocation guarded (ADR-0009), `dist/` in sync
  (2,669 lines), and the benchmarks. `cyrius coverage --min 100` passes, 82/82.
- No symbol collisions: none of samay's 151 functions or 7 variables is defined in the vendored `lib/`.
- A consumer that includes only `bayan-json`, `ai-hwaccel` and `dist/samay.cyr` still compiles and
  runs. `src/json.cyr` is untouched, so the wire format cannot have changed.

### Docs

- **The roadmap's account of F8/F9 was wrong**, as described above, and "neither consumer calls the
  cron API" no longer held. Both are corrected, and stiva is in the consumer lists.
- **The roadmap now has one pinned item left**, the write-side JSON codec at 1.4.2.

## [1.4.0] — 2026-11-01

**A scheduling pass at 100,000 tasks takes 58 ms, not 58 seconds; finished tasks can be removed; and
samay no longer writes a snapshot it cannot read back** ([ADR-0011](docs/adr/0011-bounded-task-history.md)).
This closes audit finding F5. A determinism bug found on the way is fixed too. **804 tests**, up 76.
The toolchain and deps are unchanged.

### Changed — one sort, from the stdlib

The four hand-written insertion sorts are gone, about 70 lines. Each site now calls `vec_sort_by` with
a comparator (`_task_cmp`, `_task_id_cmp`, `_node_id_cmp`, `_entry_name_cmp`). `samay_str_lt` keeps
its meaning.

| queued tasks | 1.3.0 | 1.4.0 | faster |
|---:|---:|---:|---:|
| 100 | 43.9 µs | 10.7 µs | 4× |
| 1,000 | 3.60 ms | 146 µs | 25× |
| 8,000 | 225 ms | 2.09 ms | 107× |
| 100,000 | 57.9 s | 58.0 ms | 998× |

- **Not a merge sort, as the roadmap planned.** `alloc()` never frees and these sorts run on every
  pass, so a merge sort's scratch buffer would leak each time. `vec_sort_by` allocates nothing.
- **It is not stable, and need not be.** ADR-0004 made every one of these a total order ending on a
  unique key, so each has exactly one sorted result. See *Verified* for the proof.

### Fixed — the same schedule leaves the same capacity

`_reconcile_reservations` returned capacity in hashmap order. Capacity is f64, and once a sum crosses
a power of two the order of the adds changes the low bits, and map order changes with the per-process
hash seed. Over 200 runs of one schedule, 1.3.0 left 5 different `available_cpu` values, from
92.57142857142854 to 92.5714285714286. So identical runs wrote different snapshots and could break a
utilization tie differently, against ADR-0004. Releases now run in `task_id` order: 200 runs, 200
hash orders, 1 value. It only touched tasks a consumer finished through
`scheduled_task_transition`. `complete_task` and `cancel_task` release at once.

### Added — removing finished tasks

- **`task_scheduler_remove_task(s, id)`** forgets one finished task, and returns any reservation it
  still holds. `Err(1)` for an unknown id, `Err(2)` for a task that is not finished. Cancel a task
  first: a running task is still using its node. PREEMPTED is not finished, because it goes back to
  QUEUED.
- **`task_scheduler_prune_terminal(s, before_ns)`** forgets every finished task that completed
  strictly before `before_ns`, and returns how many went. samay never prunes on its own.

Three things to know:

- **`task_scheduler_stats` counts what is left**, so pruning lowers `completed`, `failed`,
  `total_tasks` and the averages. Read lifetime counts before pruning.
- **Memory does not come back.** `alloc()` never frees. What comes back is the task's share of each
  pass, and the snapshot.
- **The hash table keeps its peak size.** A pass with nothing to place takes 21.7 ms over 100,000
  finished tasks, 2.22 ms once they are pruned, and 0.69 µs on a scheduler that never grew.

### Changed — a snapshot past the restore limit is refused

Restore has always refused a collection over `SAMAY_JSON_MAX_ITEMS` (100,000), but the writers did
not check, so samay could write a snapshot it would then refuse to read. Now `*_to_jsonv` and
`*_to_json_str` log an error and answer **0** for tasks, nodes, cron entries or a node's accelerator
profiles over that limit. A refused node refuses its scheduler.

- **The snapshot is refused whole, never truncated.** A partial one would drop records silently.
- **⚠ These functions used to always return a Str.** Check for 0 before using the result. Pruning is
  the way back: a test refuses a snapshot, prunes, and writes it.

### Consumers

- **No source change is needed**, and `dist/samay.deps` is unchanged. Nothing calls the new functions
  unless a consumer does. `vec_sort_by` is in the stdlib at every consumer's pin.
- **daimon's 56 scheduler tests and 40 main tests pass against 1.4.0**, in a scratch copy on its own
  6.6.6 pin.
- **Prune with cyrius 6.6.20 or later.** Earlier stdlibs do not count tombstones toward a rebuild.
  daimon, kavach and stiva all pin earlier versions today.
- A consumer that includes only `bayan-json`, `ai-hwaccel` and `dist/samay.cyr` still compiles on
  6.7.18 with no undefined functions and runs.

### Tests

- **Ten new tests, 76 assertions.** They cover the sort gate, hostile shapes, removal in every status,
  pruning and its boundary, churn, the write cap on all four collections, and release order.
- **`test_sort_every_site`** was added after mutation testing. Deleting the sort from
  `tasks_for_node`, `check_due_at` or the two snapshot writers could pass the whole suite, because
  the determinism tests use three or four elements. It uses 64.
- **All 34 mutations of this work are caught**, each built and run in a copy of the tree.
- **`tests/samay.bcyr` gains `pending_tasks_2000`**, so this release's claim can be re-run. Its other
  rows keep their layout.

### Performance

1.3.0 against 1.4.0, both on cyrius 6.7.18: 60 rounds, interleaved, shuffled and pinned to one CPU.
The machine was busy for part of it (load 2 to 6). Medians:

| row | 1.3.0 | 1.4.0 | Δ | p |
|---|---:|---:|---:|---:|
| `node_can_fit` | 12.31 ns | 12.30 ns | −0.1% | 0.21 |
| `priority_from_numeric` | 4.21 ns | 4.21 ns | 0.0% | 0.59 |
| `samay_uuid_v4` | 645.0 ns | 643.0 ns | −0.3% | 0.10 |
| `scheduled_task_new` | 2.23 µs | 2.23 µs | 0.0% | 0.74 |
| `cron_expr_matches` | 13.61 ns | 13.56 ns | −0.3% | 0.07 |
| `pending_tasks_2000` | 15.23 ms | 359.6 µs | **−97.6%** | <0.01 |
| snapshot restore (scratch) | 196.8 µs | 198.4 µs | +0.8% | 0.52 |
| snapshot write (scratch) | 288.0 µs | 288.1 µs | 0.0% | 0.76 |

The size table above comes from a scratch harness, best of three runs.

### Verified

- **The roadmap's entry gate.** 3,500 random inputs across the four orders match the old insertion
  sort element for element, including 2,000 in scheduling order, with priority and `created_at` tied
  constantly. The test keeps the old comparators' logic separately, so it cannot share a bug with
  them. Reverse-sorted, all-tied and already-sorted inputs of 2,000 match too.
- **Real binaries.** On a 6,000-task snapshot, 1.3.0 and 1.4.0 give byte-identical output:
  re-serialization, pending order, every node's task order, and every placement decision.
- **Old readers.** 1.0.2, 1.0.4, 1.1.2 and 1.2.2 still read a 1.4.0 snapshot and see what they saw.
- CI's steps, run locally on 6.7.18: build, 804/804 tests, fmt and lint over `src/` and `tests/`,
  every public function called by a test, every allocation guarded (ADR-0009), `dist/` in sync
  (2,566 lines), and the benchmarks. `cyrius coverage --min 100` passes, 82/82.
- No symbol collisions: none of samay's 144 functions is defined in the vendored `lib/`.

### Docs

- **The remaining repairs move into 1.4.x.** F8/F9, the cron work budget, is now 1.4.1, and the
  write-side JSON codec is 1.4.2. Their scope and order are unchanged.

## [1.3.0] — 2026-11-01

**A task's request and its assignment are two fields** ([ADR-0010](docs/adr/0010-request-and-assignment.md)).
Placing a task used to overwrite the node the caller asked for, so a requeue read the old assignment
back as a request. That is fixed. Consumers need no source change, and releases back to 1.0.2 still
read a 1.3.0 snapshot. **728 tests**, up 153. The toolchain and deps are unchanged.

### Fixed — a requeued task goes where it should, and says why

| case | 1.2.2 | 1.3.0 |
|---|---|---|
| asked for n1, fell back to n2, n1 frees, requeued | n2, "preferred node" | n1, "preferred node" |
| asked for nothing, placed on n1, n1 gets busy, requeued | n1, "preferred node" | n2, "best-fit selection" |

Both 1.2.2 rows report a preference nobody expressed, and the first ignores the one that was. The
request now survives placement and snapshots.

**This changes placement on a requeue.** A task with no request no longer stays on its old node by
accident. A first placement is unchanged.

### Added

- **`ScheduledTask_requested_node`**, the node the caller asked for. Only the caller writes it.
- **`ScheduledTask_assigned_node`**, the node `schedule_pending` last placed the task on. It stays
  after the task ends, so a finished task still says where it ran.
- **Two nullable snapshot keys**, `requested_node` and `assigned_node`, appended after `reserved_on`.
  They add about 43 bytes per task.

### Changed — `ScheduledTask_node_preference` is now a view

The struct field is gone. `ScheduledTask_node_preference` and its setter are hand-written and
behave as before: the getter answers the assignment, else the request, and the setter asks for a
node. The snapshot key `node_preference` keeps that same value. Both stay because the roadmap's plan,
narrowing the field to the request, would have broken two things without a compile error:

- **daimon's API.** `_api_task_json` publishes this getter as `"node"`, "where it was placed", and
  daimon follows this checkout through `path = "../samay"`. `node` would have turned null for every
  best-fit task.
- **Older readers.** Run through the gate below, that design lost tasks on all four old releases
  (`tasks_for_node` n1 1 of 2, n2 0 of 1).

The one difference: setting it on a task already placed changes the request, while the getter keeps
naming the assignment until the next pass.

### Old snapshots

- **A task never placed** reads back with the recorded node as its request and no assignment.
- **A placed task** reads back with the recorded node as both. Its real request was overwritten and
  cannot be recovered, so it can still report "preferred node" for a node nobody asked for. That is
  how 1.2.x read it, and it keeps a real request, such as a training job's `target_node`.
- **A snapshot that passes through an older release** loses the two keys when that release rewrites
  it, and comes back to 1.3.0 as an old snapshot.

### Consumers

- **No source change is needed.** `ScheduledTask` is 128 bytes, up from 120, and every construction
  site is inside samay. `src/training.cyr` now writes `requested_node` directly.
- **daimon's 56 scheduler tests pass on 1.2.2 and on 1.3.0**, in a scratch copy on its own 6.6.6 pin.
  It can read `ScheduledTask_assigned_node` for `"node"` if it wants the strict answer: today that
  field also shows a queued task's requested node.
- A consumer that includes only `bayan-json`, `ai-hwaccel` and `dist/samay.cyr` still compiles on
  6.7.18 with no undefined functions and runs. `dist/samay.deps` is unchanged.

### Tests

- **Seven new tests, 153 assertions:** the two requeue cases, re-targeting and a finished task's
  history, the wire keys, and one for each fixture.
- **`tests/fixtures/`** holds snapshots written by real 1.0.2, 1.0.4 and 1.2.2 binaries, from one
  program that covers every placement history. Every test run restores them.
- **All 13 mutations of the split are caught**, each built and run in a copy of the tree.
- **The 575 existing tests passed with no edits** against the split.

### Performance

**Hot paths unchanged. Writing a snapshot is 3.0% slower and restoring one 0.8% slower,** from the
two new keys on each task. 1.2.2 against 1.3.0, both on cyrius 6.7.18: 60 rounds, interleaved, shuffled
and pinned to one CPU, on a quiet machine. Medians:

| row | 1.2.2 | 1.3.0 | Δ | p |
|---|---:|---:|---:|---:|
| `node_can_fit` | 12.35 ns | 12.38 ns | +0.3% | 0.03 |
| `priority_from_numeric` | 4.24 ns | 4.24 ns | +0.1% | 0.85 |
| `samay_uuid_v4` | 650.0 ns | 648.5 ns | −0.2% | 0.81 |
| `scheduled_task_new` | 2.28 µs | 2.27 µs | −0.3% | 0.17 |
| `cron_expr_matches` | 13.77 ns | 13.77 ns | 0.0% | 0.74 |
| snapshot restore (scratch) | 201.0 µs | 202.6 µs | **+0.8%** | <0.01 |
| snapshot write (scratch) | 286.7 µs | 295.2 µs | **+3.0%** | <0.01 |

`node_can_fit` is the only suite row under p = 0.05, by 0.03 ns, and its source did not change. The
snapshot rows use the scratch harness from 1.2.1 over the same 5.8 KB snapshot, which is an old one,
so restore takes the back-compat path.

### Verified

- **The roadmap's entry gate, both directions, on real binaries.** 1.0.2 and 1.0.4 were built on
  cyrius 6.5.36 in a throwaway home, 1.1.2 on 6.6.2, 1.2.2 on 6.7.18. For each, 1.3.0 restored its
  snapshot and kept every field. The release then read 1.3.0's output back and re-emitted identical
  tasks and nodes, and it listed the same tasks per node on a native 1.3.0 snapshot. 1.0.2 is the
  strictest reader: it has no `reserved_on` and finds capacity through `node_preference`.
- **The gate can fail.** The narrower design fails it on all four releases.
- **Same history, 1.2.2's writer against 1.3.0's:** tasks and nodes are identical apart from the two
  new keys.
- CI's steps, run locally on 6.7.18: build, 728/728 tests, fmt and lint over `src/` and `tests/`,
  every public function called by a test, every allocation guarded (ADR-0009), `dist/` in sync
  (2,530 lines), and the benchmarks. `cyrius coverage --min 100` passes, 80/80.
- No symbol collisions: none of samay's 140 functions is defined in the vendored `lib/`.

## [1.2.2] — 2026-11-01

**ai-hwaccel 2.5.6: a TPU pod's profile survives a snapshot again.** This fixes the regression 1.2.1
shipped with. ai-hwaccel now gives `tpu_chips` its own bound of 16,384 instead of the 1,024 it used
for device IDs. samay's only source change is one comment. **575 tests**, up 3.

### Fixed — a TPU pod's profile is restored

For a node with one TPU profile, after a snapshot round trip:

| chips | 1.2.1 | 1.2.2 |
|---:|---|---|
| 1,024 | kept | kept |
| 4,096 (v4 pod) | **lost** | kept, and still places |
| 8,960 (v5p pod) | **lost** | kept, and still places |
| 16,384 (the bound) | **lost** | kept, and still places |
| 16,385 | lost, logged | lost, logged |

- **A snapshot that still holds the profile restores in full.** A snapshot 1.2.1 wrote with v4 and
  v5p pods restores on 1.2.2 with no warnings and re-serializes byte-identically.
- **A snapshot written after a 1.2.1 restore does not hold it, and 1.2.2 cannot bring it back.**
  1.2.1 dropped the profile from memory, so its next snapshot left it out. Restore from an earlier
  snapshot, or register the accelerator again with `node_capacity_with_tpu` or
  `node_capacity_add_accel`. 1.2.1 logged each loss as a `WARN` naming the node:
  `accelerator profile refused on restore`.

### Changed — dependency pin

| | was | now |
|---|---|---|
| ai-hwaccel | 2.5.5 | **2.5.6** (`ccdcd9c`), the latest tag |

cyrius 6.7.18 and bayan 1.11.1 are unchanged, and both are still the latest.

- **`lib/` re-vendored from an empty tree:** 54 files, and only `lib/ai-hwaccel.cyr` changed. It is
  byte-identical to the tag's `dist/` bundle. A second vendoring from empty reproduced the lock byte
  for byte, and `cyrius deps --verify` reports 54 verified, 0 failed.
- **`dist/samay.cyr`** changes its version line and that one comment. `dist/samay.deps` is unchanged.

### Still refused on restore

The logging from 1.2.1 stays, because ai-hwaccel 2.5.6 still refuses a profile past 16,384 chips or
16 TiB of device memory, and a TPU past 95 GiB per chip. That last one rules out a hand-built TPU7x
pod (192 GiB per chip). `node_capacity_with_tpu` builds v4 profiles, so of these it can only reach
the chip count, and no known hardware is that large.

### Tests

- **`test_json_node_profile_refused` moves to the new bound.** v4 and v5p pods and the bound itself
  place work after a round trip. One chip past it does not, and that node keeps its other profiles.
  Three of the new asserts fail on 1.2.1.

### Docs

- The upstream report is [archived as resolved](docs/development/issues/archive/2026-11-01-ai-hwaccel-profile-bounds.md),
  ADR-0005's correction names the new bound, and the roadmap item is gone.

### Performance

No change. 1.2.1 against 1.2.2, both on cyrius 6.7.18: 60 rounds, interleaved, shuffled and pinned to
one CPU, on a quiet machine. Medians:

| row | 1.2.1 | 1.2.2 | Δ | p |
|---|---:|---:|---:|---:|
| `node_can_fit` | 12.18 ns | 12.19 ns | +0.1% | 0.48 |
| `priority_from_numeric` | 4.06 ns | 4.04 ns | −0.3% | 0.66 |
| `samay_uuid_v4` | 617.5 ns | 618.0 ns | +0.1% | 0.69 |
| `scheduled_task_new` | 2.23 µs | 2.24 µs | +0.2% | 0.08 |
| `cron_expr_matches` | 13.30 ns | 13.37 ns | +0.5% | 0.32 |
| snapshot restore (scratch) | 196.0 µs | 196.1 µs | 0.0% | 0.56 |
| snapshot write (scratch) | 279.2 µs | 279.4 µs | +0.1% | 0.83 |

The restore cost 1.2.1 took on from bayan 1.11.1 stays.

### Verified

- **Snapshot differential.** Snapshots from 1.2.0 and 1.2.1 restore on 1.2.2 and re-serialize
  byte-identically, and a 1.2.2 snapshot of the same data restores on 1.2.1 the same way.
- CI's steps, run locally on 6.7.18: build, 575/575 tests, fmt and lint over `src/` and `tests/`,
  every public function called by a test, every allocation guarded (ADR-0009), `dist/` in sync
  (2,485 lines), and the benchmarks. `cyrius coverage --min 100` passes, 78/78.
- No symbol collisions: 2.5.6 adds one global, `PJ_MAX_TPU_CHIPS`, and samay does not use the name.

## [1.2.1] — 2026-11-01

**cyrius 6.7.18, bayan 1.11.1 and ai-hwaccel 2.5.5, the latest of each.** samay builds with 0
warnings. **572 tests**, up 14. Snapshots read both ways between 1.2.0 and 1.2.1, byte for byte.

**One regression comes with the bump, and samay can only report it.** ai-hwaccel 2.5.5 refuses a TPU
profile over 1,024 chips on restore, and a real pod has more (see *Known limit*). A node like that
loses the profile. samay now logs the loss, and the bound is reported upstream.

### Changed — toolchain and dependency pins

| | was | now |
|---|---|---|
| cyrius | 6.7.9 | **6.7.18** |
| bayan | 1.5.13 | **1.11.1**, the latest tag and the version cyrius 6.7.18 folds (commit `965298d`) |
| ai-hwaccel | 2.4.2 | **2.5.5**, the latest tag (`0586202`), built on 6.7.18 and bayan 1.11.1 |

- **`lib/` re-vendored from an empty tree** (`cyrius.lock` deleted, `cyrius lib sync`, then
  `cyrius deps`): 54 files, two more than 1.2.0. The new ones are `lib/math.cyr` and `lib/slice.cyr`,
  and `cyrius deps` vendors both from bayan-json's sidecar. So `math` does not return to
  `[deps] stdlib`, which corrects the note 1.2.0 left in `cyrius.cyml`. `lib/bayan-json.cyr` and
  `lib/ai-hwaccel.cyr` are byte-identical to their tags' `dist/` bundles, every stdlib file matches
  the 6.7.18 snapshot, and `cyrius.lock` pins both tag commits. A second vendoring from empty
  reproduced the lock byte for byte, and `cyrius deps --verify` reports 54 verified, 0 failed.
- **`cyrius deps` now prints a note about `lib/hashmap_fast.cyr`,** which `lib sync` copies and
  nothing includes. The file stays in `lib/` and the lock, as ai-hwaccel 2.5.0 left it.
- **No 6.7.x language change reached samay's code.** The build has 0 warnings, and `cyrius lint
  --strict` passes on every file in `src/`.

### Known limit — a TPU over 1,024 chips is lost on restore

`profile_from_json` has checked ranges since ai-hwaccel 2.5.5. It caps `tpu_chips` at 1,024, the
bound it uses for device IDs, and device memory at 16 TiB. A TPU v4 pod has 4,096 chips and a v5p pod
8,960, and `node_capacity_with_tpu` accepts both. Through 1.2.0 such a node round-tripped. Now it
comes back without the profile, and it can no longer place that work.

- **The bound is in `lib/`, so samay cannot change it,** and rebuilding the profile by hand would
  undo a hardening fix.
- **The loss becomes permanent at the next snapshot.** The snapshot being restored still holds the
  full profile, but the node in memory does not, so the next snapshot samay writes omits it.
- **Reported in** [`docs/development/issues/`](docs/development/issues/archive/2026-11-01-ai-hwaccel-profile-bounds.md).
  ADR-0005 said restoring samay's own snapshot never drops a record. It now carries a dated correction.

### Fixed

- **A profile refused on restore is logged.** `node_capacity_from_jsonv` keeps the node and drops the
  profile, as it always has for a refused one. That was silent, which broke samay's rule against
  silent drops once valid profiles could be refused. It is now a `WARN` naming the node
  (`_log_profile_refused`).

### Changed — what the new deps change on restore

- **A quote or backslash in a device name survives.** ai-hwaccel 2.5.5 escapes strings, so a snapshot
  no longer omits that accelerator. The `node_capacity_to_jsonv` comment now says so, and its guard
  stays for any other text that does not parse.
- **A duplicate object key or a leading-zero number refuses the whole document.** bayan 1.11.1 follows
  RFC 8259, so `*_from_json_str` answers 0 for them, in any object in the document. samay's writers
  use unique literal keys, so its own snapshots are not affected. A hand-edited one can be.

### Tests

- **Three new tests, 14 assertions:** `test_json_node_profile_refused` (1,024 chips restore, and at
  4,096 the node keeps its other profiles), `test_json_node_profile_quoted_name`, and
  `test_json_refuses_duplicate_and_leading_zero`. The first two fail on 1.2.0's code and deps, and
  the probe below shows the third's inputs were accepted there. An assert cannot see the new log line,
  so it was checked by running it.

### Consumers

- **`dist/samay.deps` lists 3 leaves instead of 4.** `chrono` left because it now arrives through
  `hashmap`, which includes `hashseed`, which includes `chrono`.
- **A consumer that includes only `bayan-json`, `ai-hwaccel` and `dist/samay.cyr`** compiles on 6.7.18
  with no undefined functions, runs the scheduler and cron JSON round trips, and reads `1/3` back
  bit-exact through `ResourceReq_from_json`.
- **daimon**, which follows this checkout through `path = "../samay"`, builds in a scratch copy on its
  own 6.6.6 pin with the same warnings as 1.2.0, 72 bytes larger.

### Performance

**Snapshot restore is 57% slower, from bayan 1.11.1.** Its parsers now read through bounds-checked
slices and keep a set to refuse duplicate keys, and its changelog prices that at about 1.5×. Writing
a snapshot is 8% slower, because `node_capacity_to_jsonv` and `_rr_node` parse text on the way out.
`tests/samay.bcyr` has no JSON row, so these two come from a scratch harness over a 5.8 KB snapshot.
The hot paths did not move.

1.2.0 on cyrius 6.7.9 against 1.2.1 on 6.7.18: 60 rounds, interleaved, shuffled and pinned to one CPU.
Medians:

| row | 1.2.0 | 1.2.1 | Δ | p |
|---|---:|---:|---:|---:|
| `node_can_fit` | 14.68 ns | 14.79 ns | +0.7% | 0.23 |
| `priority_from_numeric` | 5.33 ns | 5.41 ns | +1.4% | 0.07 |
| `samay_uuid_v4` | 770.5 ns | 780.0 ns | +1.2% | 0.49 |
| `scheduled_task_new` | 2.57 µs | 2.59 µs | +0.6% | 0.96 |
| `cron_expr_matches` | 18.26 ns | 18.00 ns | −1.4% | 0.82 |
| snapshot restore (scratch) | 130.3 µs | 204.2 µs | **+56.8%** | <0.01 |
| snapshot write (scratch) | 268.0 µs | 290.6 µs | **+8.5%** | <0.01 |

None of the five suite rows is under p = 0.05. Load rose to about 6 during the run, so the medians
sit above 1.2.0's table. Read the Δ, not the medians.

### Verified

- **Snapshot differential.** The same program built on both versions, over 6 tasks in 3 states, 9
  nodes with 9 profiles of 6 accelerator types, and 3 cron entries. A snapshot from either version
  restores on the other and re-serializes byte-identically.
- **Probe, 1.2.0 against 1.2.1.** Up to 1,024 chips and 16 TiB of device memory, both versions keep
  the profile. Past either bound, only 1.2.0 does.
- CI's steps, run locally on 6.7.18: build, 572/572 tests, fmt and lint over `src/` and `tests/`,
  every public function called by a test, every allocation guarded (ADR-0009), `dist/` in sync
  (2,484 lines), and the benchmarks. `cyrius coverage --min 100` passes, 78/78.
- No symbol collisions: none of samay's 138 functions or its globals is defined in the vendored
  `lib/` (1,886 functions).

## [1.2.0] — 2026-11-01

**cyrius 6.7.9, bayan 1.5.13, and `math` out of `[deps] stdlib`.** samay's first release on the
cyrius 6.7 language minor. No `src/` or test change, and `dist/samay.cyr` differs from 1.1.7's only
in its version line. samay builds with 0 warnings. **558 tests**, unchanged.

### Changed — toolchain and dependency pins

| | was | now |
|---|---|---|
| cyrius | 6.6.20 | **6.7.9** |
| bayan | 1.5.12 | **1.5.13**, the version cyrius 6.7.9 folds (commit `d391852`) |
| ai-hwaccel | 2.4.2 | **2.4.2**, unchanged (`4d689d5`) |

- **bayan 1.5.13, not 1.5.14.** 1.5.14 is also built on 6.7.9, but 6.7.9 folds 1.5.13, the rule
  1.1.6 and 1.1.7 followed. 1.5.14 also moves `bayan_f64_parse` onto the stdlib's `f64_parse_n`,
  which makes `math` a hard requirement, and its own benchmarks put number parsing 30–41% slower on
  its two fastest tiers.
- **ai-hwaccel stays at 2.4.2.** No tag targets 6.7.9: 2.4.2 is built on 6.6.20, and 2.5.0 moves to
  cyrius 6.7.18 and bayan 1.11.1. Its bundle compiles on 6.7.9 with 0 warnings, and
  `lib/ai-hwaccel.cyr` is byte-identical to the tag's `dist/` bundle.
- **`lib/` re-vendored from an empty tree** (`cyrius.lock` deleted, `cyrius lib sync`, then
  `cyrius deps`): 52 files, one fewer than 1.1.7, with `lib/math.cyr` gone. 31 of them changed.
  `lib/bayan-json.cyr` is byte-identical to its tag's bundle, every stdlib file matches the 6.7.9
  snapshot, and `cyrius.lock` pins both tag commits. A second vendoring from empty reproduced the
  lock byte for byte, and `cyrius deps --verify` reports 52 verified, 0 failed.
- **bayan 1.5.13's JSON sublib changes no behaviour.** `_D_DEC_CAP` and `_JP_STATE_SIZE` become
  `const`, and the stack buffers read them instead of repeating 800, 832 and 48. Its TOML fixes are
  outside `bayan-json`.

### Removed — `math` from `[deps] stdlib`

- **samay calls nothing in it.** `#derive(Serialize)` decodes f64 with `bayan_f64_from_json`, and
  `f64_parse` appears in the compiler's derive only in comments. With `math` gone, samay builds with
  no undefined functions and the 558 tests pass, bit-exact f64 round trips included. On 6.7.9 the demo
  binary goes from 676,368 bytes to 633,216.
- **It comes back with bayan 1.5.14.** `cyrius.cyml` records that, because the `# Requires` block of
  bayan 1.5.14 and later includes `lib/math.cyr`.

### Changed — roadmap

- **The four planned minors move up one.** 1.2.0 went to this bump, so the `node_preference` split
  is now 1.3.0, F5 is 1.4.0, F8/F9 is 1.5.0, and the write-side JSON codec is 1.6.0. Their scope and
  order are unchanged.

### Consumers

- **Nothing changes in what a consumer compiles.** `dist/samay.cyr` has the same body as 1.1.7's, and
  `dist/samay.deps` lists the same 4 leaves. It has not named `math` since 1.1.7.
- A consumer that includes only `bayan-json`, `ai-hwaccel` and `dist/samay.cyr` compiles on 6.7.9
  with no undefined functions, runs the scheduler and cron JSON round trips, and reads `1/3` back
  bit-exact through `ResourceReq_from_json`.

### Performance

`tests/samay.bcyr`, 1.1.7 on cyrius 6.6.20 against 1.2.0 on 6.7.9: 60 rounds, interleaved, shuffled
and pinned to one CPU. Medians:

| row | 1.1.7 | 1.2.0 | Δ | p |
|---|---:|---:|---:|---:|
| `node_can_fit` | 12.82 ns | 12.87 ns | +0.4% | 0.17 |
| `priority_from_numeric` | 4.54 ns | 4.57 ns | +0.7% | 0.08 |
| `samay_uuid_v4` | 682.0 ns | 680.0 ns | −0.3% | 0.18 |
| `scheduled_task_new` | 2.37 µs | 2.37 µs | +0.2% | 0.96 |
| `cron_expr_matches` | 14.54 ns | 14.53 ns | −0.1% | 0.65 |

No row is under p = 0.05, and none moved by more than 0.7%. The machine was not idle (load about 4),
so the absolute numbers run about 3% above 1.1.7's table. Read the Δ, not the medians.

### Verified

- CI's steps, run locally on 6.7.9: build, 558/558 tests, fmt and lint over `src/` and `tests/`,
  every public function called by a test, every allocation guarded (ADR-0009), `dist/` in sync
  (2,463 lines), and the benchmarks. `cyrius coverage --min 100` passes, 78/78.
- No symbol collisions: none of samay's 137 functions or its globals is defined in the vendored
  `lib/` (1,586 functions), and no samay identifier uses a word 6.7 reserved.

## [1.1.7] — 2026-11-01

**cyrius 6.6.20, bayan 1.5.12 and ai-hwaccel 2.4.2.** A toolchain and dependency bump: no `src/` or
test change, and the body of `dist/samay.cyr` is byte-identical to 1.1.6's. The bundle gains a
`# Requires` block, and `dist/samay.deps` lists 4 leaves instead of 23 (see *Consumers*). samay
builds with 0 warnings. **558 tests**, unchanged.

### Changed — toolchain and dependency pins

| | was | now |
|---|---|---|
| cyrius | 6.6.14 | **6.6.20** |
| bayan | 1.5.11 | **1.5.12**, the version cyrius 6.6.20 folds (commit `de460c4`) |
| ai-hwaccel | 2.4.1 | **2.4.2** (`4d689d5`), the tag built on cyrius 6.6.20 and bayan 1.5.12 |

- **These are the newest tags on 6.6.20's line.** bayan 1.5.13 moves to cyrius 6.7.5, and
  ai-hwaccel 2.5.0 to 6.7.18.
- **`lib/` re-vendored from an empty tree** (`cyrius.lock` deleted, `cyrius lib sync`, then
  `cyrius deps`): 53 files, one more than 1.1.6. The new one is `lib/poison.cyr`, which 6.6.20's
  `alloc` and `freelist` include. 28 of the other 52 changed. `lib/bayan-json.cyr` and
  `lib/ai-hwaccel.cyr` are byte-identical to their tags' `dist/` bundles, every stdlib file matches
  the 6.6.20 snapshot, and `cyrius.lock` pins both tag commits. A second vendoring from empty
  reproduced the lock byte for byte, and `cyrius deps --verify` reports 53 verified, 0 failed.
- **Neither dep changes anything samay calls.** bayan 1.5.12 has no source change, and the body of
  ai-hwaccel 2.4.2's bundle is byte-identical to 2.4.1's. Each bundle gains a `# Requires` block.

### Consumers

- **`dist/samay.cyr` opens with a `# Requires` block** that includes `random`, `assert`, `chrono`
  and `hashmap`, and `dist/samay.deps` lists those 4 leaves instead of 23. Since cyrius 6.6.18,
  distlib writes only the leaves its compile-verify proves the bundle needs. The rest arrive through
  those leaves' own includes and through the `# Requires` blocks of `bayan-json` (`result`) and
  `ai-hwaccel` (`sakshi`), both of which a consumer must still supply, as before.
- **A consumer that got a module for its own code only through samay's sidecar must now list it.**
  kavach and stiva already list all 23. daimon lists all but `result` and `sakshi`, and declares
  `[deps.sakshi]` itself. A scratch copy of daimon 2.4.3, on its own 6.6.6 pin and resolving
  `path = "../samay"`, builds the same way against 1.1.6 and 1.1.7: 3,313,248 bytes and the same
  warnings. One of those warnings is an undefined `bayan_json_v_obj_get_by_cstr`, which its bayan
  1.5.6 pin predates; it comes from samay 1.1.6, not from this release.
- **The bundle works with nothing else in scope.** A consumer that includes only `bayan-json`,
  `ai-hwaccel` and `dist/samay.cyr` compiles with no undefined functions and runs the scheduler and
  cron JSON round trips. `1/3` reads back bit-exact through `ResourceReq_from_json`.
- **`math` left the sidecar, and that is safe.** cyrius 6.6.20's `#derive(Serialize)` decodes f64
  through `bayan_f64_from_json`, not `f64_parse`. samay's own `[deps] stdlib` still lists `math`,
  though a scratch build without it passes all 558 tests and the benchmarks.

### Performance

`tests/samay.bcyr`, 1.1.6 on cyrius 6.6.14 against 1.1.7 on 6.6.20: 60 rounds, interleaved, shuffled
and pinned to one CPU. Medians:

| row | 1.1.6 | 1.1.7 | Δ | p |
|---|---:|---:|---:|---:|
| `node_can_fit` | 12.45 ns | 12.47 ns | +0.1% | 0.32 |
| `priority_from_numeric` | 4.31 ns | 4.33 ns | +0.4% | 0.02 |
| `samay_uuid_v4` | 663.0 ns | 663.0 ns | 0.0% | 0.79 |
| `scheduled_task_new` | 2.30 µs | 2.31 µs | +0.2% | 0.13 |
| `cron_expr_matches` | 13.94 ns | 13.96 ns | +0.1% | 0.55 |

No row moved by more than 0.4%. `priority_from_numeric` is the only one under p = 0.05, by 0.02 ns,
and its source did not change. Not traced further.

### Verified

- CI's steps, run locally on 6.6.20: build, 558/558 tests, fmt and lint over `src/` and `tests/`,
  every public function called by a test, every allocation guarded (ADR-0009), `dist/` in sync
  (2,463 lines), and the benchmarks. `cyrius coverage --min 100` passes, 78/78.
- No symbol collisions: none of samay's 137 functions or its globals is defined in the vendored
  `lib/`, which grew from 1,529 functions to 1,632.

## [1.1.6] — 2026-10-03

**cyrius 6.6.14, bayan 1.5.11 and ai-hwaccel 2.4.1, and `rust-old/` removed.** The 18
`bayan_json_v_obj_get` calls in `src/json.cyr` read through `bayan_json_v_obj_get_by_cstr`, so a
consumer that builds `dist/samay.cyr` on cyrius 6.6.13 or later (kavach) no longer gets 18
`#deprecated` warnings from it. samay builds with 0 warnings. **558 tests**, unchanged.

### Changed — toolchain and dependency pins

| | was | now |
|---|---|---|
| cyrius | 6.6.6 | **6.6.14** |
| bayan | 1.5.7 | **1.5.11**, the version cyrius 6.6.14 folds (commit `aeb13d2`) |
| ai-hwaccel | 2.4.0 | **2.4.1** (`5fc564c`) |

- **`lib/` re-vendored from an empty tree** (`cyrius lib sync`, then `cyrius deps`): 52 files,
  one more than 1.1.5. The new one is `lib/hashmap_fast.cyr`, which 6.6.14's stdlib pulls in.
  `lib/bayan-json.cyr` and `lib/ai-hwaccel.cyr` are byte-identical to their tags' `dist/`
  bundles, and `cyrius.lock` pins both tag commits.
- **`src/json.cyr`: `bayan_json_v_obj_get` → `bayan_json_v_obj_get_by_cstr`**, all 18 call sites,
  and the one in `tests/samay.tcyr`. bayan 1.5.10 deprecated the bare name. Every key that reaches
  them is a string literal (52 literal arguments to the `_jv_*`, `_rr_from` and `_ce_from`
  readers), the case `_by_cstr` is for, so the lookups are unchanged.
- **ai-hwaccel 2.4.1** removes the 3 deprecation warnings its bundle printed here. It changes
  nothing samay calls: its three renamed calls sit behind `profile_from_json_str`'s field readers,
  with the same keys.
- **Coverage reads 78/78.** 6.6.14's `cyrius coverage` no longer counts `src/main.cyr`'s `main`,
  the demo entry. The 78 library functions are the same, all referenced.

### Removed — `rust-old/`

The Rust oracle is retired: 7 files, 1,479 lines of `src/lib.rs`.
[`docs/development/rust-old-removal.md`](docs/development/rust-old-removal.md) holds the audit
that cleared it. Every public item and all 53 tests are mapped, and everything the port
dropped is recorded there. 1.1.5 fixed the three blockers that audit found.

- **Anchor:** tag `1.1.5` (`7f39cab`, on GitHub) is the last revision with the tree, and
  `git show 1.1.5:rust-old/src/lib.rs` reads it. Every `rust-old/src/lib.rs:N` citation
  in the ADRs, comments and tests refers to that tag. `CLAUDE.md` and the ADR index say so
  once, rather than each citation being rewritten, so no source file and no test changed.
- **`CLAUDE.md`:** the "cross-check against `rust-old/`" principle became "divergence needs
  an ADR", and the "do not modify `rust-old/`" rule was dropped.
- **Other references:** the README and getting-started layouts, the getting-started
  workflow step, `state.md`, the roadmap, and the `.gitignore` entry.

The removal changed no `src/` file and no test.

### Upstream — the coverage-tool weakness is filed

The finding behind 1.1.5's strict coverage check is filed against cyrius as
`docs/development/issues/2026-09-23-samay-coverage-counts-substrings-and-comments-as-references.md`.
It includes a three-function reproduction that passes `--min 100` with one function
referenced. Once cyrius matches whole identifiers outside comments, the strict half of CI's
"Every public function is called by a test" step can be reconsidered.

### Performance

`tests/samay.bcyr`, 1.1.5 on cyrius 6.6.6 against 1.1.6 on 6.6.14: 60 rounds, interleaved, shuffled
and pinned to one CPU. Medians:

| row | 1.1.5 | 1.1.6 | Δ | p |
|---|---:|---:|---:|---:|
| `node_can_fit` | 12.5 ns | 12.5 ns | 0.0% | 0.86 |
| `priority_from_numeric` | 4.3 ns | 4.3 ns | 0.0% | 1.00 |
| `samay_uuid_v4` | 656.5 ns | 667.0 ns | +1.6% | <0.01 |
| `scheduled_task_new` | 2.32 µs | 2.32 µs | +0.1% | 0.30 |
| `cron_expr_matches` | 14.0 ns | 14.0 ns | +0.3% | 0.28 |

`samay_uuid_v4` is 10 ns slower. Its source did not change, and neither did the Linux path of
`sys_getrandom`, the syscall that dominates it (6.6.14 added only a macOS clamp). Not traced
further. The other four rows are unchanged.

### Verified

- CI's steps, run locally on 6.6.14: build, 558/558 tests, fmt and lint over `src/` and
  `tests/`, every public function called by a test, every allocation guarded (ADR-0009),
  `dist/` in sync (2,463 lines), and the benchmarks. `cyrius coverage --min 100` passes.

## [1.1.5] — 2026-09-23

**Every assertion ported from the Rust oracle can now fail, and every public function has a
test that calls it.** This prepares for deleting `rust-old/`
([removal readiness](docs/development/rust-old-removal.md)). No `src/` change.
**558 tests** (was 475). Coverage is 79/79 functions, now gated in CI.

### Fixed — assertions that could not fail

The `rust-old/` review found these. Each was confirmed by running the assertion's own
expression in a probe.

| Assertion | Problem | Now |
|---|---|---|
| "two uuids differ", "ids differ" | `str_eq_cstr` takes a C string. Given a `Str`, its `strlen` measures the header, so `str_eq_cstr(u, u)` returns 0 for a UUID compared with itself | `str_eq`, plus a self-check that the comparator can answer "equal" |
| "util 0 initially", "zero-capacity util 0" | `f64_to(util) == 0` truncates, so any utilization in [0, 1) passed. Measured passing at 82% | `f64_eq` |
| "avail cpu 2", "avail cpu 4 after release" | The same truncation accepted a whole core of slack | `f64_eq` |
| "negative cpu_cores clamped to 0", "available_cpu clamped to total" | The same truncation | `f64_eq` |
| "0.0 cpu bit-exact" | Compared an f64 with an integer using `==`; this was the test build's one compiler warning | `f64_eq`. The test build is now warning-free |
| `test_invalid_transitions` | Never checked its QUEUED → CANCELLED step, which the oracle `unwrap()`ed. If that step broke, the next assertion still passed, starting from QUEUED | Asserted |
| `test_schedule_fallback_when_full` | Indexed the decisions without checking one existed; the oracle asserted `len == 1` | Asserted |

### Added — a test that calls every public function

`cyrius coverage` reported 59/79. It counts a function as covered when its name appears
anywhere in `tests/*.tcyr`, including inside a longer name or a comment. That credited
two functions nothing called:
- `cron_scheduler_check_due`, which is a prefix of `check_due_at`;
- `samay_str_lt`, which only comments mention.

The real figure was 57/79. It is now 79/79, and every one is an actual call.

| Test | What it pins |
|---|---|
| `test_status_transition_matrix` | The oracle's transition table as data, all 49 pairs. The oracle's own tests checked 9 |
| `test_priority_class` | Every band boundary, including through the constructor's clamp |
| `test_samay_str_lt` | The ADR-0004 tie-break comparator: prefixes, equality, empty strings, and unsigned bytes (0xC3 sorts after `z`) |
| `test_resource_req_clone` | A real deep copy, and that each cron fire owns its own requirements |
| `test_cron_add_entry_prebuilt` | The direct port of the oracle's `add_entry`, including its empty-name guard |
| `test_cron_check_due_wallclock` | The wall-clock entry point every Rust cron test used. The watermark is the wall clock, and nothing fires twice in one minute |
| `test_cron_next_after` | Same day, strictly after, the next Feb 29 (2028), and -1 for Feb 31 |
| `test_training_preferred_accel` | All six methods; only two had been checked |
| `test_json_jsonv_embed` | The 14 `*_to_jsonv` / `*_from_jsonv` functions. Each type, embedded in an outer document, round-trips byte-identically, and each decoder rejects a missing node and a non-object |

**Mutation-proven.** Nine source mutations were applied one at a time, each run against both
suites:

| Mutation | 1.1.4 suite | 1.1.5 suite |
|---|---|---|
| `cron_scheduler_add_entry` loses its empty-name guard | 475/475 pass | 2 fail |
| `cron_scheduler_check_due` reads epoch 0, not the clock | 475/475 pass | 1 fails |
| `cron_expr_next_after` is not strictly after | 475/475 pass | 1 fails |
| `samay_str_lt` sorts a prefix after its extension | 475/475 pass | 2 fail |
| RUNNING → QUEUED becomes legal | 475/475 pass | 2 fail |
| `resource_req_clone` returns the same pointer | 475/475 pass | 4 fail |
| QLoRA prefers GPU-or-TPU | 475/475 pass | 1 fails |
| An empty node reports 50% utilization | 475/475 pass | 1 fails |
| Priority classes shift by one | Caught: a preemption assertion, then a segfault | 6 fail, naming the band boundaries, then the same segfault |

The epoch-0 mutant is caught only by the watermark assertion. Minute 0 of 1970 still
matches `* * * * *`, so "the first check fires" passes regardless.

`test_json_jsonv_embed` is not mutation-proven. The `*_json_str` wrappers call the same
functions, so the round trip was already exercised through them. What the test adds is the
contract a consumer relies on: a samay object embedded in the consumer's own document comes
back intact, and each decoder rejects a missing or non-object node.

### Changed — CI gates coverage

A new CI step, "Every public function is called by a test", runs two checks:
- `cyrius coverage --min 100`;
- a stricter pass: every public function in `[lib].modules` must be called, meaning its
  whole name followed by `(`, outside a comment.

The stricter pass exists because the tool's rule can be satisfied without a call. The step
was verified in both directions, running the exact block from `ci.yml` under
`bash -eo pipefail`:
- It passes on this tree.
- It fails on the 1.1.4 tests (74%).
- It fails on a planted untested function.
- It fails on a function mentioned only in a test comment, where the tool alone reports
  "gate OK: 100%".

`CLAUDE.md`'s cleanliness gate now lists the coverage command. The Rust crate gated at 80%
line coverage (`rust-old/codecov.yml`). This is a different measure, and it is only a floor:
it proves every function is called, not that every line runs.

### Changed — ADR-0006 corrected

The ADR described the oracle's cron model with field names it never had (`interval_secs`,
`last_run`). It also gave a first-fire rule the oracle did not follow: "fires `interval`
seconds after registration". In fact the oracle fires a never-fired entry on the first
`check_due`. Finally, the ADR did not record that relative intervals, sub-minute or measured
from the last run, have no replacement. All three are now corrected, because the ADR becomes
the only record of that model once `rust-old/` is deleted.

### Added — `docs/development/rust-old-removal.md`

This is the removal-readiness review, in the form kavach used. It maps every public item
and all 53 Rust tests, and it records what the port dropped: ten `tracing` events, the error
text, and relative intervals. It also lists the references to update and the removal
commands.

### Verified

- `cyrius test`: **558 / 558**. The test build compiles with no warnings.
- `cyrius coverage`: 79/79. The strict check finds all 78 library functions called.
- fmt is clean. lint reports 0 warnings and 0 untracked deferrals. The ADR-0009 alloc guard
  passes. `distlib --check` is in sync; the only change to the bundle is its version header.
  Bench: 5/5.

### Performance

No `src/` change. Three bench runs are within noise of 1.1.4: `scheduled_task_new` at
2.206 / 2.203 / 2.225 µs, and `cron_expr_matches` at 13 ns.

## [1.1.4] — 2026-09-23

**Dependencies to latest: ai-hwaccel 2.3.23 → 2.4.0, bayan 1.5.6 → 1.5.7.** No `src/` change.
cyrius stays at 6.6.6: the vendored stdlib already matched the 6.6.6 snapshot byte for byte. Two
effects reach samay's snapshots, and both are now tested. A near-tie f64 that 1.1.3 restored one
ULP high now restores exactly. And a node snapshot now carries ai-hwaccel's schema-v6
`shared_memory_bytes`. **475 tests** (was 465), all CI gates clean.

### Changed — dependency pins

| | was | now |
|---|---|---|
| cyrius | 6.6.6 | 6.6.6 (unchanged; `lib/` stdlib byte-identical to the snapshot) |
| bayan | 1.5.6 | **1.5.7** |
| ai-hwaccel | 2.3.23 | **2.4.0** |

`cyrius deps` re-vendored exactly two files, `lib/bayan-json.cyr` and `lib/ai-hwaccel.cyr`, each
byte-identical to its tag's `dist/` bundle; `cyrius.lock` pins the tag commits (`746ef31`,
`ae4f9a1`). No stdlib leaf was added or removed: neither dep's `.deps` sidecar changed.
ai-hwaccel 2.4.0 pins bayan 1.5.6 itself, but that dep is feature-gated and features resolve from
the root manifest only, so samay still vendors a single `bayan-json.cyr`, at 1.5.7.

What reaches samay, checked function by function against the two tags:

- **Placement: nothing.** `requirement_satisfied`, `find_satisfying_profile` and the five
  `profile_cuda/rocm/tpu/gaudi/neuron` constructors are byte-identical from 2.3.23 to 2.4.0.
  2.4.0's headline change (a GPU seen by two backends listed once, `profiles_dedup`) lives in
  ai-hwaccel's detection post-passes, which samay never calls; nodes are built from explicit
  profiles.
- **Profile layout: grew, harmlessly.** `PROFILE_SIZE` 160 → 176 (`shared_mem` in 2.3.28, `pci_id`
  in 2.4.0). samay never sizes or copies a profile; it holds ai-hwaccel's pointers.
- **bayan: the parse side only.** Of `dist/bayan-json.cyr`'s functions, only `bayan_f64_parse` and
  its new private `_d_*` helpers changed. The emitter `bayan_f64_to_json` is identical, so
  everything samay *writes* is unchanged. That includes daimon's one samay codec call,
  `SchedulingDecision_to_json`.

### Fixed — a near-tie f64 no longer restores one ULP off

bayan 1.5.7's f64 parser is correctly rounded. 1.5.6 returned a neighbouring double for about 2 in
10⁵ values, and samay's restore path decodes through it. Measured through samay itself, with the
same node snapshot restored by each tree:

```
total_cpu = 0x3E1BDA70DB50D19F   (shortest repr 1.621274542797433e-9)
samay 1.1.3 (bayan 1.5.6)  ->  0x3E1BDA70DB50D1A0   one ULP high
samay 1.1.4 (bayan 1.5.7)  ->  0x3E1BDA70DB50D19F   exact
```

samay's own suite could not have seen this. None of its nine "bit-exact" f64 assertions uses a
value at a rounding near-tie: they use 1/3, 2/3, 3/2, 1.0, 8.0, 6.0, 1e-9 and 0.0. They also compare
with f64 `==`, which tests equality of value, not of bits, so it cannot tell -0.0 from 0.0.
`test_json_parity_boundaries` now pins this vector and compares the bits. It fails on the 1.1.3
tree (`got …912, expected …911`) and passes on 1.1.4.

### Changed — node snapshots carry `shared_memory_bytes` (ai-hwaccel schema v6)

`node_capacity_to_jsonv` embeds `profile_to_json` output verbatim, so the key ai-hwaccel 2.3.28
added appears in samay's snapshot for any profile whose memory is partly or wholly system RAM:
Apple's Metal GPU and Neural Engine, the client NPUs, and GH200. Discrete CUDA/ROCm, TPU, Gaudi and
Neuron profiles share nothing and serialize exactly as before.

```
1.1.3: {"accelerator":"Metal GPU","accel_type_id":3,…,"memory_bytes":51539607552,"family":"GPU"}
1.1.4: {"accelerator":"Metal GPU","accel_type_id":3,…,"memory_bytes":51539607552,"family":"GPU","shared_memory_bytes":51539607552}
```

Old snapshots still restore. Without the key, `profile_from_json` derives the shared part from the
type. A 1.1.3 snapshot, restored and re-serialized, yields exactly the 1.1.4 bytes. No consumer is
affected today: kavach, daimon and stiva never restore a samay snapshot.

**`test_json_node_shared_memory` (9 assertions).** It checks that the key survives a snapshot and
that a 1.1.3 snapshot still reads. The 1.1.3 fixture is real output of the 1.1.3 tree, not
hand-written. Metal alone cannot prove that restore *reads* the key, because Metal's shared part is
what its type implies anyway. So the test adds a GH200: a CUDA card, whose type shares nothing,
with 480 GiB of its 576 GiB in Grace RAM. Only the key can carry that value. Mutation-proven by
overriding one ai-hwaccel function at a time in a scratch copy:

| mutation | assertions that go red |
|---|---|
| `profile_to_json` stops emitting the key | Metal key present; GH200 restored from key |
| `profile_from_json` ignores the key | GH200 restored from key; GH200 re-serialize |
| `profile_new` stops deriving the shared part | Metal key present; re-serialize; 1.1.3 → 1.1.4 bytes |

Without the GH200 case, the second mutation passes every assertion.

⚠ **Symbol hygiene: "last definition wins" does not hold for calls compiled before the second
definition.** The first mutation harness placed the overrides after `src/json.cyr`. The compiler
warned `duplicate fn 'profile_to_json' (last definition wins)`, yet a canary override that made
`profile_to_json` emit nothing left all 474 tests green. `json.cyr`'s calls had already bound to
ai-hwaccel's definition. With the override moved above the `src/` includes, the same canary turns
four assertions red. So a duplicate definition does not simply replace the other: **callers
compiled before the second definition keep the first, and callers after it get the second.** That
makes a collision worse than the warning suggests, which is why the pre-release scan matters.
Separately, the harness could not just edit `lib/ai-hwaccel.cyr`. `cyrius build` put back a
vendored file whose contents no longer matched `cyrius.lock`, and it did so even with `--no-deps`.

### Verified

- `cyrius test`: **475 / 475**. `cyrius bench tests/samay.bcyr`: 5 / 5. The `./build/samay` demo
  runs and places both tasks.
- `fmt --check` is clean on every `src/*.cyr`, `tests/*.tcyr` and `tests/*.bcyr` file. `lint` shows
  0 warnings and 0 untracked deferrals on every `src/*.cyr`. The ADR-0009 alloc guard passes.
- `cyrius distlib --check`: in sync. The only change to `dist/samay.cyr` is its `# Version:` header.
- Symbol hygiene: 177 samay symbols (fns, globals, enum variants, struct names) against 2,198 in the
  vendored closure. **0 collisions**, and no dependency symbol falls inside samay's
  derived-accessor namespaces. The scan is not vacuous: it catches a planted `profiles_dedup`,
  which is new in 2.4.0.

### Performance

No change, as expected. None of the five rows reaches the changed code: `node_can_fit` measures the
`REQ_NONE` path, and nothing benchmarked parses JSON. Three runs each:

| | 1.1.3 | 1.1.4 |
|---|---|---|
| `node_can_fit` | 12 / 12 / 13 ns | 12 / 12 / 12 ns |
| `priority_from_numeric` | 4 / 4 / 4 ns | 4 / 4 / 4 ns |
| `samay_uuid_v4` | 621 / 620 / 612 ns | 616 / 612 / 620 ns |
| `scheduled_task_new` | 2.220 / 2.224 / 2.218 µs | 2.215 / 2.205 / 2.222 µs |
| `cron_expr_matches` | 13 / 13 / 13 ns | 13 / 13 / 13 ns |

## [1.1.3] — 2026-09-22

**samay now owns every Str it retains.** Seven constructors stored the caller's pointer instead of
a copy, and samay's consumer was serving another client's HTTP request body back as a task name.
Plus the toolchain move to cyrius 6.6.6. **465 tests** (was 448), all CI gates clean.

### Fixed — constructors retained the caller's Str instead of owning it

Every constructor that keeps a `Str` stored the pointer it was handed, so a samay record lived
exactly as long as its *caller's* buffer. daimon hands in `jget` results — views into an HTTP
request buffer its server **reuses** for the next connection. Measured on the live daimon binary:

```
POST /v1/scheduler/tasks {"name":"ORIGINAL_TASK_NAME"}
(one unrelated request from another client)
GET  /v1/scheduler/tasks/<id>  ->  "name":"ZZZZZZZZZZZZZZZZZZ"
```

Another client's request body, served back as this task's name. The rule belongs in the library,
not in each caller: **a constructor that keeps a Str must own it, because it cannot know how long
the caller's lives.** daimon 2.2.1 had to defend at its own boundary; with this release it no
longer needs to.

The consumer surfaced two sites. A sweep of every constructor found **20 retained Str fields across
8 functions** — the same class, most never reached by anyone yet:

| function | fields now owned |
|---|---|
| `scheduled_task_new` | `name`, `description`, `agent_id` — the live one |
| `node_capacity_new` | `node_id` — also the scheduler's **map key** for that node |
| `scheduling_decision_new` | `task_id`, `assigned_node`, `reason` |
| `preemption_action_new` | `preempted_task_id`, `preempting_task_id`, `reason` |
| `cron_task_template_new` | `name`, `description`, `agent_id` |
| `cron_entry_new` | `name` |
| `training_job_template_new` | `model_id`, `dataset` |
| `scheduled_task_from_jsonv` | `task_id`, `name`, `description`, `agent_id` |

All 20 route through one helper, `_samay_own(s, who)`, in `src/types.cyr`.

**It honours [ADR-0009](docs/adr/0009-oom-policy.md) rather than just passing its gate.** `str_clone`
returns 0 on OOM, and the CI regex only matches literal `= alloc(` — so an unguarded clone would
have been green and wrong, which is precisely the class ADR-0009 names as the dangerous one ("a null
**escapes as struct data**"). A 0 from the clone panics with `samay: out of memory in <fn>`. A 0
*input* is different: `0` is samay's None sentinel for optional Str fields, so it passes through
uncloned — never crashing in `str_len(0)`, never mistaken for an OOM. Both behaviours are asserted.

⚠ **The restore path was not live-broken, and is changed anyway.** `scheduled_task_from_jsonv` gets
its strings from bayan's parser, which must build fresh buffers because it decodes JSON escapes — so
they were already owned. It is routed through the helper because it duplicates
`scheduled_task_new`'s field-setting under a comment reading *"MUST track scheduled_task_new"*: an
ownership rule that lives in one copy and not the other is exactly the drift that comment exists to
prevent. A clobber test cannot distinguish fixed from unfixed there, so none is claimed.

**Mutation-proven**: `test_ownership_retained_strs` builds each input over a mutable buffer,
constructs, overwrites every source byte, and asserts the record still reads the original. With
`_samay_own` reduced to a pass-through (1.1.2's behaviour), **16 of its 17 assertions fail**; the
17th is the None-passthrough, which holds either way by design.

### Changed — cyrius pin 6.6.2 → **6.6.6**, dependency pins

| | was | now |
|---|---|---|
| cyrius | 6.6.2 | **6.6.6** |
| bayan | 1.5.5 | **1.5.6** |
| ai-hwaccel | 2.3.22 | **2.3.23** |

`lib/` is re-vendored from the 6.6.6 snapshot: 23 files updated, one added (`alloc_cx.cyr`, the
allocator peer for the cx bytecode target, new in cyrius 6.6.5), none removed.

### Performance

`scheduled_task_new`, isolated from the toolchain change by building the same tree twice — once
with `_samay_own` as a pass-through — and running the two interleaved, 9 pairs:

| | median |
|---|---:|
| 1.1.2 behaviour (store caller's pointer) | 2.031 µs |
| 1.1.3 (own three Strs) | 2.210 µs |
| **cost of ownership** | **+179 ns (+8.8%)** |

Non-overlapping distributions (2.027–2.047 vs 2.203–2.232 µs). Three short copies per task, paid
once at submission; nothing on the scheduling hot path (`node_can_fit`, `cron_expr_matches`)
changes.

## [1.1.2] - 2026-09-10

**Migrated to the cyrius 6.6.x value form.** Unblocks kavach, which vendors samay.

### Changed — cyrius pin 6.5.36 → **6.6.2**

cyrius 6.6.0 flipped `Result`/`Option`/`Either` declared `: stack` to a value form — a payload
variant returns a `(tag, payload)` REGISTER PAIR and allocates nothing; `payload()` is gone.

- `src/scheduler.cyr` — 2 sites, both the **propagation trap**: `if (is_err_result(r) == 1)
  { return r; }` returns the payload alone, so `Err(1)` from a rejected state transition would
  reach the caller as `tag=1`, `is_err_result == 0` — a refused cancel/complete reading as
  SUCCESS, and capacity released for a task still using it. Now `return Err(r_v);`.
- `src/cron.cyr` — 1 site.
- `tests/samay.tcyr` — 29 sites, `tests/samay.bcyr` — 1.

### Changed — dependency pins

| dep | from | to |
|---|---|---|
| `bayan` | 1.5.2 | **1.5.5** |
| `ai-hwaccel` | 2.3.19 | **2.3.22** |

⚠ The `bayan` bump was **required, not hygiene**. bayan 1.5.2's `dist/bayan-json.cyr` still reads
payloads the boxed way (`var fd = load64(fd_r + 8);`), which the value form rejects outright.
bayan migrated its own source and shipped it in 1.5.5; samay was simply pinned behind it, and
propagated the stale bundle to every samay consumer — which is how it surfaced in kavach.

### Fixed — a determinism test whose premise seeded hashing removed

`test_det_schedule_colliding` asserted that two opposite insertion orders produce **different**
raw `map_values` order, as a self-validating guard that the `samay_str_lt` tie-break is doing real
work. cyrius 6.6.x added `lib/hashseed.cyr` — per-process seeded hashing, a security fix closing a
measured **934x** hash-flooding DoS — so bucket index now depends on a seed drawn fresh in every
process.

With linear probing, insertion order changes iteration order **only when two keys collide**, and
whether these four ids collide is now a property of the seed. So the assertion holds on some runs
and fails on others; asserting the opposite is flaky for the identical reason (measured: 1 failure
in 3 runs, then 1 in 12). **A seed-dependent fact is not assertable in either direction.**

⭐ The guard was **relocated, not deleted**. Non-vacuity now rests on asserting the FULL sorted
sequence, which is *stronger* than what it replaces: raw map order is random per process, so a
scheduler that failed to sort would emit that random order and fail on almost every run. Verified
stable 15/15 runs.

## [1.1.1] — 2026-08-30

**Two measured wrong-answer paths closed, and a named abort everywhere else an
allocation can fail.** 446 assertions (was 432). No public signature changed, no
wire-format change — all 28 guards are pure insertions, so zero test churn and
zero change for kavach, daimon or stiva.

### The scope this release was planned with was wrong

The roadmap said an unchecked `alloc()` "becomes a wild write at a small
address." **It does not.** Every one of the 16 raw sites stores to the fresh
pointer at a field offset ≤ 112, against `vm.mmap_min_addr = 65536` — so the
store traps in the guard page. Measured across six modules: exit 139 at the first
store, deterministically, inside the named constructor. Fifteen of sixteen store
at offset 0 on the very next line. Guarding those buys a **message**, not a fix.

The real defect was in eleven allocation points that are **not raw `alloc(`
tokens** — `vec_new`, `map_new_str`, `str_new`, `str_builder_build` — which a
mechanical `grep alloc(` never saw. Those are where a null **escapes as struct
data** and the constructor returns an object that looks healthy.

### Fixed — a task was placed on a corrupt node, with no fault

`node_capacity_new` stored `vec_new()`'s result into `accel_profiles` unchecked.
On OOM that is 0; for a CPU node the `gpu_available` branch is skipped, so nothing
touches the null vec and **the struct is returned intact**. Measured:
`node_capacity_can_fit` answered **1** for a `REQ_NONE` requirement, and a full
`task_scheduler_schedule_pending` pass **placed a task on the corrupt node** — one
decision, no error. It died much later in `vec_len(0)` on the JSON path.

A successful but wrong placement is the class this project's resource-awareness
and determinism rules exist to forbid. `node_capacity_from_jsonv` had the
identical bug on the restore path.

### Fixed — a null task_id that crashes on someone else's request

`samay_uuid_v4` returned `str_new(out, 36)` unchecked. The null `Str` becomes
`ScheduledTask.task_id` and then a hashmap key — and it does **not** fault there,
because `hash_str_v` null-guards. The task inserts under bucket 0 and `map_size`
becomes 1. The SIGSEGV lands on a **later, unrelated submit** that probes into
slot 0 and reaches `str_eq(0, key)`: measured at the 8th, 10th and 10th subsequent
submit across three runs. Nondeterministic, cross-frame, and unattributable to the
allocation that actually failed.

The *listed* site in that module (`alloc(37)`) fails immediately and harmlessly.
The unlisted one was the bug.

### Added — [ADR-0009](docs/adr/0009-oom-policy.md), 28 guards, and a CI gate

The policy: **check every allocation samay performs whose result it returns or
stores into one of its own structs, and `panic` on 0. Never propagate an OOM.**
A null must never leave the function that created it.

`return 0` was rejected on reproduced evidence, not taste — a propagated 0 travels
*further*: a null `CronTaskTemplate` survived three API layers reporting a healthy
`len=1` before faulting, and a two-task snapshot with one OOM-0 record restored as
`tasks=1` with **exit 0** — the task silently lost, the restore reporting success,
contradicting samay's own never-silently-drop rule. In the JSON readers 0 is
already spent: ADR-0005 gives it the meaning "reject this record", so an OOM-0
would drop a well-formed record from a valid snapshot *and* make the ADR-0005
regression suite pass for the wrong reason. `preemption_action_new` has the same
collision with "no candidate needs preempting".

`Err` is unavailable structurally: `Ok`/`Err` each heap-allocate 16 bytes, so
building the error needs the allocation that just failed. In `cron_expr_parse`
that is total — under true OOM it cannot return at all.

Because the OOM branch is not unit-testable (`fail_after_n_allocs` intercepts
`alloc_via`, not bare `alloc()`), two things pin this instead:
- `test_no_null_fields_from_constructors` — asserts no constructor returns a
  struct with a null field. This is what would have caught the `accel_profiles`
  bug.
- **A CI gate** asserting every raw `alloc(` in `src/` has a `panic` within a few
  lines, verified to fail when a guard is removed. Prose does not keep a rule.

### Not claimed
This is **not** a crash fix for the 16 listed sites — they already trapped, and
now do so with a name instead of an anonymous `signal 11`. Nothing here changes
the benchmarks, so no performance claim is made.

## [1.1.0] — 2026-08-30

**Cron catch-up counts stop overstating their own precision.** 432 assertions
(was 416). No public signature changed, no wire-format change.

This release is smaller than the roadmap said it would be, because verifying the
three planned items against current source found **two already closed or not
worth doing**. That check is recorded below rather than quietly dropped — see
*Planned and dropped*.

### Fixed — a capped due-count was stated as if it were exact

`_cron_count_due` short-circuits at `CRON_MAX_COUNT` (100,000). When it does, the
value it returns is a **floor**, not the true count — the catch-up window holds
**527,040** minutes, so a `* * * * *` entry genuinely has 527,040 due occurrences
while the function reports 100,000. Both callers then stated that figure as fact:

- `_cron_log_skip` — "skip policy dropped 99,999 missed occurrence(s)"
- `_cron_log_catchup_cap` — "fired 1000 of 100000 due occurrence(s)"

Off by **427,040** in the worst case. samay's domain principle is that a missed
schedule is never silently dropped; reporting a wrong number is a quieter version
of the same failure, so the count now carries a `capped_out` flag and both logs
prefix the figure with `>=` when it is a floor.

**The cap itself is deliberately kept.** Measured on 6.5.36: a *matching* minute
costs roughly 40× a missing one, because a match passes the v1.0.3 prefilter and
reaches `epoch_to_date`. So `* * * * *` over a full window is **28.9 ms** capped
at 100,000, against **~153 ms** uncapped — 5× more work to make a log line exact.
Saying `>=` is free. The stale comment claiming the count is "accurate for
realistic downtimes" (false past ~69 days for a per-minute entry) is corrected.

### Added
- `test_cron_count_capped_flag` — pins that a per-minute expression trips the cap
  and is flagged a floor, that a daily expression over the same window is exact
  and unflagged, and that a short recent window is neither capped nor clamped.
- `test_task_status_name` — `task_status_name` has zero callers in `src/`,
  `tests/`, the bench, or either consumer, but it is exported public API and
  mirrors `samay_training_method_name`, which *is* used in three places. Removing
  an exported symbol is a major-version action, so it is kept and pinned instead
  of deleted.

### Planned and dropped — verified against source, not assumed

Two of the three items this release was scoped around turned out not to be work:

- **Clamp `last_fired` to `>= now - CRON_SCAN_WINDOW_SECS` on restore**
  (audit Rec 4). **No-op.** `_cron_count_due` already floors `start` at
  `min_start`, so an ancient watermark and a clamped one scan the identical
  527,040-minute window — measured 3.93 ms vs 3.93 ms, indistinguishable. The
  only thing the clamp would change is suppressing `_cron_log_clamp`, a **true**
  warning that occurrences older than the window were dropped. It would trade
  nothing for less information.
- **Saturating subtraction in the stats averages** (audit Rec 6). **Already
  shipped** — `if (ms < 0) { ms = 0; }` and `if (wms < 0) { wms = 0; }` have been
  in `task_scheduler_stats` since `e3861d2 "rust port parity"`, the original
  port. Rec 6 was filed as "no confirmed finding, still worth it" and was already
  satisfied when written.

Both were carried on the roadmap as open. They were listed from the audit's
recommendation text without re-checking the code — the exact failure the
roadmap's own trigger-discipline note warns about, committed by the note's
author. The roadmap now records both under *Considered and rejected*.

## [1.0.4] — 2026-08-30

**Concurrency audit — the risk v1.0.3 left explicitly unretired.** samay now states a
threading contract, and closes the one race that could bite a caller who honours it.
416 assertions (was 406). No public signature changed; one additive function.

Everything below was measured on x86_64 with threaded harnesses, not reasoned about.

### Added
- **`samay_init()`** — additive, public. Forces the process-global lazy initialisers
  samay depends on to run while the caller is still single-threaded.
  `task_scheduler_new()` and `cron_scheduler_new()` call it, so the ordinary shape
  (build, then spawn) is covered automatically.
- **[ADR-0008](docs/adr/0008-threading-contract.md)** — the contract, the measurements,
  and why samay deliberately does *not* take an internal lock.

### Fixed
- **A racing thread could evaluate a cron expression against the wrong date.**
  `lib/chrono.cyr`'s `_chrono_init_mdays` publishes the month-length table pointer
  *before* filling it, so a second thread sees non-zero, skips the init, and reads an
  all-zero table — `epoch_to_date`'s month loop then never breaks and reports month 13.
  **This needs no shared state**: two threads with entirely separate schedulers still
  share that global, so it breaks callers who are honouring the single-threaded contract.
  Measured 14/200 process runs with threads tightly synchronised, and 1/400 through
  samay's own public API in the worst realistic shape; 0 with the pre-warm.
  The defect is in `lib/`, which samay must not modify, so this closes the window from
  outside. Upstream ask filed: `_chrono_init_mdays` should fill a local and publish last,
  the order `bayan-json`'s `_d_init_tables` already uses correctly.

### Documented — not fixed, deliberately
Sharing one scheduler across threads corrupts it. This is now stated in the README, both
module headers, and ADR-0008 rather than papered over with a lock:
- **Node reservations are lost, towards over-admission.** 8 threads × 160,000 reserves on
  one node: `running_tasks` 43,299 against 160,000 expected, and `available_cpu` *higher*
  than the truth — samay would place work on a node with no room, the exact failure the
  resource-aware-placement principle exists to prevent.
- **The tasks hashmap corrupts its own bookkeeping.** 8 threads submitting 8,000 tasks:
  one lost outright, and the map's internal count read 7,911 against 7,999 occupied slots.
- **`lib/sakshi.cyr` has unsynchronised global state** (ring indices, span depth, trace
  ids); concurrent logging can interleave output. Observability only.

**Why no internal lock:** `task_scheduler_get_task`, `pending_tasks`, `tasks_for_node`
and `cron_scheduler_list_entries` all return **raw pointers** into scheduler-owned
structs. A mutex would protect the lookup and release before the caller touches what it
was handed — an object that looks safe, invites the assumption, and still corrupts. That
is worse than an honest contract. Making the API lockable means not returning interior
pointers: a redesign, not a patch.

### Verified safe (measured negatives worth recording)
- **The allocator.** `lib/thread.cyr` arms the shared-heap lock *before* the clone, and it
  is a real atomic CAS with fences — no startup window. 8 threads, 80,000 allocations,
  0 overlapping blocks. Every samay operation allocates, so this was the load-bearing one.
- **`samay_uuid_v4`.** 200,000 uuids across 8 threads, 0 duplicates — `task_id`
  uniqueness, which ADR-0004 depends on, holds under concurrency.
- **bayan's decimal tables** fill then publish; correct as written.
- **v1.0.3's `_reconcile_reservations`** held up under a completer/reconciler race with no
  phantom capacity.

### Parity note
The Rust oracle enforced this statically: `&mut self` on every mutating method meant the
compiler rejected concurrent mutation outright. Cyrius cannot express that, so a
compile-time guarantee has become a documented runtime one. Recorded in ADR-0008 rather
than left implicit.

## [1.0.3] — 2026-08-29

**P-1 audit sweep: two correctness defects fixed, ADR-0005's contract completed, and the
first CI gate on the artifact consumers actually compile.** 406 assertions (was 296).
No public signature removed or changed; one additive function and one additive nullable
JSON key. kavach 3.8.0 and daimon 2.0.0 need no migration.

Findings came from a multi-agent sweep across eight dimensions (security, memory safety,
arithmetic, Rust parity, cron, determinism/JSON, performance, refactor/test-gaps): 45 raw
findings, 43 surviving adversarial refutation. The two most severe were both found *off*
the finder axis — one by a completeness critic asking what nobody had run.

### Fixed — correctness

- **A node was permanently retired after two successful task completions.**
  `node_capacity_release` had exactly one caller, reachable only from `cancel_task`, and
  there was no completion API at all. An 8-core node went to 0.000 available CPU after two
  ordinary completions while `stats` reported 0 running — availability decayed
  monotonically with throughput, making resource-aware placement structurally
  unimplementable. Capacity is now returned on **every** exit from the running set, via
  reconciliation at the head of `schedule_pending` plus a new
  `task_scheduler_complete_task`. The same defect leaked on `SCHEDULED → QUEUED` and
  double-reserved on re-placement. **This is inherited from the Rust oracle, which has the
  identical shape** — diverging deliberately, per [ADR-0007](docs/adr/0007-reservation-lifecycle.md).
- **`*/N` in day-of-month or day-of-week was silently ignored.** `_cron_parse_field`
  correctly sets Vixie's star flag for any field beginning with `*`, but the matcher then
  *discarded that field's mask* instead of AND-ing it. Equivalent to Vixie only for a bare
  `*` (an all-ones mask, so AND is the identity) — but `*/2` over DOM is the odd days. So
  `0 0 */2 * *` fired 365 days a year instead of 183, and `0 0 * * */2` fired 7 days a week
  instead of 4. Both masks are now always applied ([ADR-0006](docs/adr/0006-cron-expression-model.md)).
  Blast radius is provably confined to that one shape, verified by a 1,610,253-pair
  differential sweep. **An existing test asserted the defect and stated the wrong rule in
  its comment; it was rewritten from the Vixie source.**
- **A backward clock step re-fired already-fired occurrences.** `last_fired` was stored
  unconditionally, so an NTP correction or VM restore rewound the watermark — 9 tasks for
  6 distinct minutes, with `task_id`s a consumer cannot deduplicate. The watermark now
  only moves forward; a regression is logged instead.
- **Re-enabling a disabled cron entry fired a silent burst.** The watermark froze while
  disabled, so the whole disabled interval counted as missed: 720 tasks after a 30-day
  disable of `0 * * * *`, logging nothing (only the *capped* path logged). Disabled
  entries now track the clock, and every catch-up burst is logged.
- **A profile containing a quote or backslash destroyed itself on serialization.**
  ai-hwaccel writes string values unescaped, so `_parse` returned 0 and bayan rendered the
  child as literal `null` — restore then dropped the accelerator, turning a node that
  could fit a GPU task into one that could not, purely by round-tripping. Now skipped with
  a warning rather than emitted as data-losing output.
- **Training deadlines could wrap into the past.** `dur_seconds` multiplies by 1e9;
  above ~9.2e9 seconds the product overflowed i64 while still passing the `max > 0` guard.
  Now clamped to the available headroom and logged.

### Fixed — hardening (completes [ADR-0005](docs/adr/0005-restore-input-validation.md))

ADR-0005 promised rejection when a required field is *"missing **or the wrong type**"*.
The wrong-type half was unimplemented for the two nested leaves, which bridged through
their `#derive` codec — and that codec cannot fail: it allocs and returns a pointer
whatever it is handed, over kernel-zeroed pages. So a string, int, array, `null` or `{}`
in `resource_requirements` all produced a **non-zero, all-zero** `ResourceReq` (which fits
any node), and every `req == 0` guard downstream was dead code.

- Nested `resource_requirements` / `expr` are now read explicitly and type-checked.
- `ResourceReq` numerics are clamped. Negative values previously ran *backwards* through
  `node_capacity_reserve` — which computes `available - required` and so **added**
  capacity, driving `available` above `total` and utilization to −61.
- `NodeCapacity` enforces `0 ≤ available ≤ total` on all three axes and rejects
  non-finite f64. A snapshot with `available_cpu: 1e18` against `total_cpu: 1.0` made that
  node win every placement forever; `1e400` became `+Inf`, making utilization NaN.
- `_best_fit_node` guards NaN utilization. Every IEEE comparison against NaN is false, so
  both `f64_lt` and `f64_eq` failed and the ADR-0004 tie-break was skipped entirely —
  letting hashmap bucket order pick the winner, the one thing ADR-0004 exists to prevent.
- Empty `task_id` / `node_id` / cron entry `name` are rejected (all are map keys); flag
  fields compared with `== 1` are normalised to 0/1; out-of-domain enums fall back to
  their default rather than being clamped to a nearest bound that invents a meaning.

### Added

- `task_scheduler_complete_task(s, id, final_status)` — additive.
- `ScheduledTask.reserved_on` — additive nullable JSON key. v1.0.2 readers ignore it;
  v1.0.3 readers reconstruct it from a pre-1.0.3 snapshot. Tested both directions.
- **CI now gates on `cyrius fmt`, `cyrius lint`, `cyrius distlib --check` and `cyrius bench`.**
  `dist/samay.cyr` is the only artifact consumers compile and nothing had ever checked it
  was in sync. Note `fmt`/`lint` take a *file* argument — a bare `cyrius fmt --check`
  prints usage and exits 0, so a gate written that way checks nothing.
- [ADR-0006](docs/adr/0006-cron-expression-model.md) also records, retroactively, the
  v0.3.0 replacement of the oracle's interval model with cron expressions — a divergence
  that shipped without one.

### Performance

- **`cron_expr_matches` 282 ns → 22 ns (12×), miss path now alloc-free** — 4,800,000 →
  3,312 bytes per 100k missing calls. `epoch_to_date` allocates 48 bytes with no free and
  walks years from 1970; the matcher called it before testing any bitmask. Closes the
  alloc-free-matching roadmap item carried since M2.
- **Placement scan 1,996,000 → 3,992 bytes** at 200 nodes × 500 pending (500×):
  `_best_fit_node` rebuilt the whole node vector once per pending task.

### Tests

296 → 406 assertions. New: the capacity-conservation invariant (the assertion whose
absence let the headline defect ship), the cron differential guard, back-compat snapshot
restore, and the parser features that had **zero** coverage — every `@shortcut`
expansion, month/day names, DOW `7`→Sunday folding. Swapping the `@monthly` and `@weekly`
literals previously left all 296 assertions green.

### Known / deferred

Stable O(n log n) sorts + terminal-task pruning (F5), the cron cross-entry work budget
(F8/F9), upstream hash seeding (F4), and the write-side codec optimisation are tracked in
[`docs/development/roadmap.md`](docs/development/roadmap.md). Concurrency was **not**
audited: whether `TaskScheduler`/`CronScheduler` are safe under concurrent access is
unknown, and every figure here is single-threaded.

## [1.0.2] — 2026-08-29

**Maintenance: toolchain 6.5.36, ai-hwaccel 2.3.19, bayan on the focused JSON sublib.**
No behavior change to the scheduler; 296/296 assertions still green.

### Changed
- **Toolchain** pinned to Cyrius **6.5.36** (was 6.4.69). CI reads the pin from
  `cyrius.cyml`, so no workflow edit was needed.
- **ai-hwaccel** 2.3.15 → **2.3.19**.
- **bayan** now consumed as a git dependency at **1.5.2**, taking `dist/bayan-json.cyr`
  — the focused JSON sublib — instead of the vendored 641 KB stdlib monolith
  (`lib/` drops from 641 KB to 100 KB for this dependency). bayan graduated out of
  the stdlib snapshot in 1.5.2 and ai-hwaccel 2.3.19 pulls the sublib transitively;
  keeping the monolith alongside it vendored **both** files and produced 27
  duplicate JSON definitions resolved by last-def-wins — precisely the silent-bug
  class samay's own symbol-hygiene principle forbids.
- **`src/json.cyr` now calls the fully-qualified `bayan_json_v_*` spelling.** The
  short `json_v_*` aliases live only in bayan's monolith, not the sublib. The
  qualified names exist in *both* packagings, so this is strictly more portable:
  consumers of `dist/samay.cyr` may vendor either bayan module. No signature or
  behavior change — the aliases were one-line forwarders.

### Fixed
- **`json_v_parse_str` no longer exists in bayan** — renamed upstream to
  `json_v_parse_buf` (`_str` is a Cyrius dispatch suffix and collided with
  `X_str` routing). samay's `_parse` helper called it, so the build emitted
  `undefined function 'json_v_parse_str'`. Now calls `bayan_json_v_parse_buf`,
  which is the same function body under the new name.
- **Benchmark suite restored — it had been segfaulting since v0.5.0.**
  `tests/samay.bcyr` passed bare cstring literals to APIs that became `Str`-taking
  in the ADR-0003 migration; `cron_expr_parse` then ran `str_data` over a cstring
  and died (SIGSEGV, exit 139) before reporting the last benchmark. Literals are
  now wrapped in `str_from`, hoisted outside the timed loops so the 16-byte header
  allocation is not folded into the reported figures. All 5 benchmarks report
  again; `docs/benchmarks.md` refreshed with the first numbers since v0.4.0.
- Reformatted `src/main.cyr` and `tests/samay.tcyr` for the 6.5.36 formatter's
  canonical continuation indent (whitespace only).

## [1.0.1] — 2026-07-21

**Symbol-hygiene fix — `uuid_v4` → `samay_uuid_v4`.** samay's `uuid_v4` collided with
libro's incompatible `uuid_v4(buf)` (a buffer-writing UUID generator used by libro's
security-critical audit chain); under the ecosystem's last-def-wins linking, bundling
both silently broke one. Surfaced while integrating daimon (which depends on libro).
Renamed samay's generator to the namespaced `samay_uuid_v4` — the fix samay's own
"symbol hygiene" domain principle mandates. No behavior change; only the internal
`scheduled_task_new` and the uuid tests referenced it (no known external consumer did).

## [1.0.0] — 2026-07-21

**v1.0 — the Rust → Cyrius port is complete.** Every v1.0 criterion is met; no source
change lands in this release beyond the version stamp — it marks the milestone. The
surface has been stable since the 0.2.0 parity port and hardened release-by-release
through 0.7.0.

### v1.0 criteria — all met
- **Surface parity** with the frozen Rust oracle (`rust-old/`), verified test-for-test (0.2.0).
- **Real cron** — 5-field expressions with parse-time validation + Vixie DOM/DOW rule, and
  an explicit, always-logged missed-schedule catch-up/skip policy (0.3.0).
- **Resource-aware placement** through ai-hwaccel device profiles —
  `requirement_satisfied()`, no accelerator task fits a node without a matching profile
  ([ADR-0002](docs/adr/0002-ai-hwaccel-profile-placement.md), 0.4.0).
- **JSON `Serialize`/`Deserialize`** for every public type — `#derive(Serialize)` leaves +
  a bayan `json_v` container codec; full scheduler snapshot/restore is byte-identical, f64
  bit-exact (0.5.0).
- **Deterministic scheduling** — every ordering-sensitive path breaks ties on a unique key,
  never hashmap iteration order; fuzz-verified across all `map_values` sites
  ([ADR-0004](docs/adr/0004-deterministic-tie-breaks.md), 0.6.0).
- **Security audit** — multi-lens review + adversarial PoC + live CVE/0day research
  ([`docs/audit/2026-07-21-audit.md`](docs/audit/2026-07-21-audit.md)); crash-class
  remediated with fail-closed restore validation ([ADR-0005](docs/adr/0005-restore-input-validation.md), 0.7.0).
- **Downstream consumer green** — **kavach 3.8.0** sizes its sandboxes from a samay
  `ResourceReq` against `dist/samay.cyr`.
- **Benchmarks** captured; **CHANGELOG** complete from 0.2.0; `fmt`/`lint` clean; 296/296
  assertions.

### Notes
- **Toolchain:** requires cyrius ≥ 6.4.69 (the derive's Grisu2 f64 JSON codec).
- **Not in v1.0** (tracked): daimon integration — samay is the extraction of daimon's own
  scheduler, so it is a breaking major migration rather than an additive one. Audit
  follow-ups Rec 3–5 (stable O(n log n) sort, cron aggregate budget, upstream hash
  seeding) remain non-blocking hardening items.

## [0.7.0] — 2026-07-21

**M5 (part 2) — security audit + restore-path hardening.** A multi-lens security audit
(code review + adversarial PoC + live CVE/0day web research) of the untrusted-input
surface — cron parsing and JSON snapshot restore. Report:
[`docs/audit/2026-07-21-audit.md`](docs/audit/2026-07-21-audit.md). 10 confirmed findings,
all denial-of-service on the snapshot-restore path (no Critical/High, no corruption/RCE);
the parser boundaries and the 2024–2026 cron/JSON CVE classes were found closed.

### Fixed — security (fail-closed restore validation, [ADR-0005](docs/adr/0005-restore-input-validation.md))
- **Null-`Str` deref SIGSEGV DoS** on snapshots missing required fields (F1/F2/F3): the
  `*_from_jsonv` deserializers now **reject** a record (`return 0`) when a required `Str`,
  nested struct, or map-key field is absent or the wrong type, matching Rust serde. A
  malformed record is dropped by the container loop, not fatal; well-formed snapshots
  restore unchanged.
- **Input-validation divergences from Rust** (F6/F7): `priority` clamped to 1–10 and
  `status` range-checked on restore; `NodeCapacity` u64-domain fields (memory/disk/
  running_tasks) clamped to ≥0 via `_jv_uint`.
- **Unbounded-allocation DoS** (F4/F5 vector): `SAMAY_JSON_MAX_ITEMS` (100000) caps
  restored `tasks`/`nodes`/`entries`/`accel_profiles`; larger arrays reject the snapshot.

### Tests
- 13 new security regression guards (**283 → 296**): required-field rejection per record
  type, malformed-record-dropped-not-fatal, priority clamp, negative-resource clamp.

### Notes
- Tracked audit follow-ups (Rec 3–5, non-ship-blocking): stable O(n log n) sort +
  terminal-task pruning; cron aggregate-work budget; upstream stdlib hash seeding. The
  size cap bounds these to a finite worst case; the residual is bounded DoS, deferred
  rather than risk a sort rewrite destabilising the v0.6.0 determinism guarantee.

## [0.6.0] — 2026-07-21

**M5 (part 1) — deterministic scheduling.** Every ordering-sensitive path now breaks ties
on a unique key (`task_id` / `node_id` / cron entry `name`) instead of hashmap iteration
order, via one shared `samay_str_lt` comparator. Intentional divergence from the Rust
oracle, which left ties to randomized `HashMap` order — see
[ADR-0004](docs/adr/0004-deterministic-tie-breaks.md). Fuzz harnesses, security audit, and
consumer integration remain open M5 items toward v1.0.

### Changed
- `pending_tasks`/`schedule_pending` tie-break by `task_id`; `best_fit_node` by `node_id`
  on equal utilization; `preempt_if_needed` by `task_id` on equal priority+created_at;
  `tasks_for_node` returns `task_id`-sorted; `cron` `list_entries`/`check_due_at` emit in
  entry-`name` order. Non-tied decisions are unchanged (all parity assertions still pass).
- `src/json.cyr`'s local string comparator folded into the shared `samay_str_lt`.

### Tests
- 7 determinism guards (**237 → 281**): opposite-insertion-order decision equality,
  best-fit tie → lowest node_id, `tasks_for_node` ordering, cron listing order, plus
  three from a 6-probe fuzz pass — **hash-colliding** task_ids (self-validating: proves
  the raw bucket order differs, then that decisions don't), the preempt tie-break, and
  cron listing across a map rehash. The fuzz pass found **0 residual gaps** across all
  10 `map_values` sites.

## [0.5.0] — 2026-07-21

**M4 complete — JSON `Serialize`/`Deserialize` for every public type.** Leaf types
via `#derive(Serialize)` (0.4.1); container types (pointer/vec/map fields) via bayan's
`json_v` value-tree API in the new `src/json.cyr`. `TaskScheduler_to_json_str` /
`_from_json_str` is the full scheduler+cron snapshot/restore. Hardened by a 6-lens
adversarial verification pass (0 codec bugs). 237/237 assertions.

### Added
- `src/json.cyr`: `to_jsonv`/`from_jsonv` (node) + `to_json_str`/`from_json_str` (Str)
  for `TrainingJobTemplate`, `CronTaskTemplate`, `ScheduledTask`, `NodeCapacity`,
  `CronEntry`, `CronScheduler`, and `TaskScheduler` (the top-level scheduler snapshot).
- ai-hwaccel dep bumped `2.3.14 → 2.3.15`; `NodeCapacity.accel_profiles` delegates each
  profile to ai-hwaccel's `profile_to_json`/`profile_from_json` (lossless, incl. TPU
  chip counts). A `NodeCapacity` round-trips and the rebuilt node still satisfies the
  same `requirement_satisfied` placement (M3 property preserved).
- 68 new roundtrip assertions (**169 → 237**): container roundtrips, a full scheduler
  snapshot→restore→re-serialize identity check, TPU-placement parity, plus 5 regression
  guards from the verification pass (string/UTF-8 fidelity, determinism-under-reorder,
  empty collections, malformed-input robustness, numeric boundaries).

### Notes
- **Determinism:** maps (cron entries, scheduler tasks/nodes) serialize as arrays
  sorted by key `Str`, so output is byte-identical regardless of hashmap iteration
  order — samay's determinism principle, now covered on the wire.
- Nested leaf structs (`ResourceReq`, `CronExpr`) bridge through their `#derive` codec
  (exact, since leaves have no `Str` fields); container `Str` fields go through the
  bayan DOM, which escapes/unescapes correctly.

## [0.4.1] — 2026-07-20

Toolchain `6.4.67 → 6.4.69` (Grisu2 round-trip-correct f64 JSON), the `Str`
representation migration that JSON serialization requires, and the first slice of
M4 — `#derive(Serialize)` on the leaf types. Container types (pointer/vec/map
fields) remain for a later release; **v0.5.0 (full M4)** is not yet complete.

**M4 groundwork — string representation migrated to `Str`.** Prerequisite for JSON
`Serialize`/`Deserialize`: `#derive(Serialize)` core dumps on a cstr held in a
`Str`-typed field. See [ADR-0003](docs/adr/0003-str-string-representation.md).

### Changed — breaking (pre-1.0)
- Every samay string is now a real `Str` (ptr+len) instead of a cstr. `uuid_v4()`
  returns `Str`; task/node hashmaps are `map_new_str()` (content-hashed keys);
  `cron_expr_parse` takes a `Str`. Callers passing string literals into samay
  constructors now need `str_from("…")`.
- `task_status_name` / `samay_training_method_name` still return static cstr
  literals — display helpers, not stored state.

**M4 — JSON `Serialize` for leaf types (via `#derive`).** On toolchain 6.4.69 (which
landed the Grisu2 round-trip-correct f64 JSON codec), the all-scalar/all-`Str` types
now derive their JSON codec.

### Added
- `#derive(Serialize)` on `ResourceReq`, `SchedulingDecision`, `PreemptionAction`,
  `SchedulerStats`, `CronExpr` — emits `Type_to_json(ptr, sb)` /
  `Type_from_json(bayan_json_parse(js))`. f64 fields (`cpu_cores`, `score`)
  round-trip **bit-exact**; verified including a semantic check that a deserialized
  `CronExpr` matches the same instants as the original. 39 new roundtrip assertions
  (**130 → 169**, all green).
- `bayan` (JSON/YAML/TOML) and `math` (`f64_parse`) declared in `[deps].stdlib`;
  toolchain pin `6.4.67 → 6.4.69`.

### Notes
- The migration to `Str` is behavior-preserving against the `rust-old/` oracle; the
  demo and benchmarks are unaffected.
- **Container types are next, via the library — not hand-rolled.** `ScheduledTask`,
  `NodeCapacity`, `CronEntry`/`CronScheduler`, `TaskScheduler` and
  `TrainingJobTemplate` (nullable `target_node`) hold pointer/vec/map fields or a
  nullable `Str`, which the derive can't handle (it inlines nested structs and its
  flat-parser `from_json` doesn't unescape). These compose over bayan's `json_v`
  value-tree API (`json_v_obj_set`/`json_v_arr_push` → `json_v_build`; read via
  `json_v_parse`/`json_v_obj_get`), which handles escaping, nesting and arrays
  natively. `NodeCapacity` delegates each accel profile to ai-hwaccel ≥2.3.15's
  `profile_to_json`/`profile_from_json`. The eventual service boundary
  (daimon/kavach) carries these bodies over `sandhi`.

## [0.4.0] — 2026-07-18

**M3 — resource-aware placement via ai-hwaccel.** Node accelerator availability
is now a list of real ai-hwaccel device profiles; placement delegates to
ai-hwaccel's `requirement_satisfied()`. See [ADR-0002](docs/adr/0002-ai-hwaccel-profile-placement.md).

### Added
- `NodeCapacity.accel_profiles` — a vec of ai-hwaccel accelerator profiles.
  `node_capacity_add_accel(node, profile)` attaches `profile_cuda` / `profile_rocm`
  / `profile_tpu` / `profile_gaudi` / `profile_neuron` (chainable).
- 5 placement tests (gaudi/neuron/any-accelerator require a real profile;
  `add_accel` wiring; TPU insufficient-chips). **130/130 assertions pass.**
- Demo registers a real 8-chip TPU-v5p node via `add_accel`.

### Changed — breaking (pre-1.0)
- `node_capacity_can_fit`'s accelerator check delegates to ai-hwaccel
  `find_satisfying_profile()` / `requirement_satisfied()`; the flat
  `gpu_available` / `tpu_available` / `tpu_chip_count` fields are removed. Parity
  constructors kept: `node_capacity_new(…, gpu=1)` → a CUDA profile,
  `node_capacity_with_tpu(node, chips)` → a TPU profile.

### Fixed — intended divergence from the Rust oracle (ADR-0002)
- `REQ_GAUDI` / `REQ_AWS_NEURON` / `REQ_ANY_ACCELERATOR` now require an **actual
  matching accelerator profile** on the node. The Rust port's `_ => true` stub
  fit them on any node — including accelerator-less ones — violating the
  "never schedule an accelerator task without checking availability" rule.

### Reviewed
- Focused 2-lens adversarial review (placement correctness + integration/lifetime): 0 findings.

## [0.3.0] — 2026-07-18

**M2 — cron correctness.** Replaces the interval+hour/minute trigger model with
real cron expressions and an explicit missed-schedule policy.

### Added
- `src/cronexpr.cyr` — standard 5-field cron parser + matcher: `*`, `N`, `N-M`,
  lists, `*/step`, `N-M/step`, 3-letter month/day names, and
  `@hourly`/`@daily`/`@weekly`/`@monthly`/`@yearly` shortcuts. Vixie/crontab(5)
  DOM–DOW rule, DOW `0|7` = Sunday. **Validated at parse time** (Err on any
  malformed field). `cron_expr_matches`, `cron_expr_next_after`.
- **Missed-schedule policy**: `CRON_CATCHUP` (one task per missed occurrence,
  capped at 1000) vs `CRON_SKIP` (fires once, logs the drop). Missed occurrences
  are always logged via sakshi — never silently discarded.
- Deterministic `cron_scheduler_check_due_at(c, now_ns)` (injected clock).
- Benchmark `cron_expr_matches` 298 ns; 12 new cron tests (incl. 6 regression
  tests from the adversarial review). **121/121 assertions pass.**

### Changed — breaking (pre-1.0)
- Cron API replaced: `cron_scheduler_add(c, name, expr_str, template, enabled,
  missed_policy)` (parses + validates the expression) supersedes the
  interval-based `cron_entry_new(name, interval, hour, minute, …)`. Entries are
  built from cron strings now.

### Fixed — from a 4-lens adversarial review (7 confirmed findings, 0 dismissed)
- **HIGH**: occurrences older than the ~366-day catch-up window are now **logged
  when dropped** (were silently discarded — violated the no-silent-skip invariant).
- Vixie DOM/DOW **star rule keys off the field's first character**, so a list like
  `15,*` is not mis-flagged as star and `*/step` in DOM/DOW is treated as star.
- `CRON_SKIP` logs an **accurate** dropped count (was capped at 1000).
- Trailing comma (`0,30,`), overlong/overflowing numeric fields, and pre-1970
  (negative) match times are now rejected/guarded.
- `cron_expr_next_after` scan window widened to ~10 years (reaches Feb-29 schedules).

### Known limitations
- `cron_expr_matches` allocates via `epoch_to_date` per call (~298 ns); a long
  post-downtime catch-up scan allocates proportionally. Alloc-free matching is a
  roadmap perf item.

## [0.2.0] — 2026-07-18

Cyrius port at **feature + test parity** with the Rust v0.1.x library. The
Rust source is preserved at `rust-old/` as the parity oracle.

### Added
- Full Cyrius (6.4.67) port across `src/{uuid,types,scheduler,cron,training}.cyr`,
  bundled to `dist/samay.cyr` via `cyrius distlib`.
- 108 unit-test assertions (44 test functions) in `tests/samay.tcyr` mirroring
  the Rust suite — **108/108 passing** (`cyrius test`).
- Hot-path benchmarks (`tests/samay.bcyr`), x86_64: `node_can_fit` 28 ns,
  `priority_from_numeric` 4 ns, `uuid_v4` 686 ns, `scheduled_task_new` 2.24 µs.
- RFC-4122 v4 UUID task ids from the kernel CSPRNG (`src/uuid.cyr`).

### Changed — port representation (see `docs/adr/0001-port-representation.md`)
- `chrono::DateTime<Utc>` → i64 epoch-ns (`lib/chrono` `dt_*`); `Option<DateTime>` → `0` sentinel.
- Payload enums flattened: `TaskStatus::Failed(String)` → `TASK_FAILED` + `fail_reason`;
  `AcceleratorRequirement::Tpu{min_chips}` → `accel_req` (ai-hwaccel `REQ_*`) + `accel_min_chips`.
- `tracing`/`anyhow` → `lib/sakshi` + `lib/result`; structs are `#derive(accessors)` heap
  pointers; strings are cstr.
- `TrainingMethod`/`training_method_name` renamed to `SamayTrainMethod`/`samay_training_method_name`
  to avoid a collision with ai-hwaccel's identically-named symbols.

### Dependencies
- `ai-hwaccel` 2.3.14 (`AcceleratorRequirement` `REQ_*`); Cyrius stdlib
  (chrono, hashmap, random, result, sakshi, str, vec, …).

### Notes
- `TaskStatus`/`AcceleratorRequirement` JSON shape differs from Rust serde (int-tagged);
  runtime behavior is equivalent. Full `Deserialize` + roundtrip tests are deferred to a later release.
- The chrono stdlib additions this port needed (`DateTime`/`Duration`/`strftime`) were
  proposed and **landed in cyrius 6.4.67**
  (`docs/development/proposals/archived/2026-07-18-chrono-datetime-duration-format.md`).

## [0.1.0]
- Rust library (pre-port), preserved at `rust-old/`.
