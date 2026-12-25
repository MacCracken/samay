# samay — Roadmap

> **Last refreshed**: 2026-12-24 (v1.5.2)
>
> **Forward-looking only.** Nothing shipped belongs here — per-release detail
> lives in [`../../CHANGELOG.md`](../../CHANGELOG.md) (complete from 0.1.0), the
> decisions in [`../adr/`](../adr/), and live state in [`state.md`](state.md).
>
> **Every forward item has a version.** A pin fixes the order, not a date. An item moves when
> its gate is met. Repairs take a patch, features a minor, and removals wait for
> 2.0.0. The only unpinned items wait on an event outside this repo:
> see [Event-gated](#event-gated--no-pin-by-design).

> **Current**: **v1.5.2**, cyrius pin **6.7.24**, floor **6.7.10**, deps ai-hwaccel **2.6.0** +
> bayan-json **1.11.7**. Gates green: **1,830 assertions**, **16/16 benchmarks**,
> coverage **89/89** public functions (each called by a test; 6.6.14 stopped counting `main`), lint 0-warn / 0
> untracked deferrals, fmt clean, `dist/` in sync (4,632 lines), 0 symbol collisions
> against the vendored deps. `src/` is 9 modules. The 1,479-line Rust oracle was
> retired after 1.1.5 ([`rust-old-removal.md`](rust-old-removal.md)).

## The arc at a glance

| Version | Theme | Risk | Gate to entry |
|---|---|---|---|
| **1.6.0** | Preemption: placed tasks and several victims | medium | an ADR on the new return shape: this is next |
| **1.7.0** | Deadlines and `network`: make them work, or mark them for removal | medium | one ADR each |
| **1.8.0** | Accounting: stats counters, lifetime totals, failure reasons | low | an ADR on lifetime totals as wire state |
| **2.0.0** | Removals: `samay_init`, stats meanings, whatever 1.7.0 rejected | high | every consumer on 1.8.x |

The repairs finished with 1.4.6, and 1.5.1 audited everything to date, so the features after it start
from a swept base. Every consumer has since moved to 1.5.1 ([state.md](state.md)), so nothing here waits
on one but 2.0.0.

---

## 1.6.0 onward — features

### 1.6.0 — preemption

*Entry gate*: an ADR on the new return shape, since `PreemptionAction` names one victim.

- [ ] **Placed tasks can be chosen.** A SCHEDULED task holds capacity and cannot be preempted today.
- [ ] **More than one victim.** A task needing 8 cores on a node holding two 4-core tasks gets no
  answer today, because one victim has to be enough. Since 1.5.0 the same goes for a task needing
  four GPUs held by four one-GPU tasks.

### 1.7.0 — deadlines and `network`

*Entry gate*: one ADR each. Both are stored, serialized and read by nothing, so each must start doing
something or be marked for removal in 2.0.0.

- [ ] **Deadlines.** Order by them within a priority, or say plainly that they are only stored.
- [ ] **`ResourceReq.network`.** Give nodes a network capability to match it against, or retire it.

### 1.8.0 — accounting

*Entry gate*: an ADR on lifetime totals, which are new wire state.

- [ ] **Stats that say what they mean.** Add `cancelled` and `scheduled` alongside today's fields.
  Today cancelled counts as completed and placed counts as queued. The old meanings go in 2.0.0.
- [ ] **Lifetime totals.** Pruning lowers `task_scheduler_stats`, because samay keeps none
  ([ADR-0011](../adr/0011-bounded-task-history.md)).
- [ ] **Failing a task with a reason.** `complete_task(TASK_FAILED)` has nowhere to put one.

---

## 2.0.0 — removals

*Entry gate*: every consumer on 1.8.x. This is the only release allowed to break a public name.

- [ ] **Remove `samay_init`.** It has done nothing since 1.4.3, and stays until now only because it
  is public.
- [ ] **`completed` and `queued` stop including cancelled and placed tasks.** 1.8.0 adds the honest
  counters first, so consumers can move before the meanings change.
- [ ] **Remove whatever 1.7.0 rejected.**

---

## Event-gated — no pin, by design

Only these two: each waits on something outside this repo, and a version number would just rot.

- [ ] **Opt-in concurrent-entry detector** — a debug mode that notices two threads inside one
  scheduler and aborts. Considered in the 1.0.4 audit and deliberately not built
  ([ADR-0008](../adr/0008-threading-contract.md)). *Event*: a consumer adopting a threaded shape.
- [ ] **agnos verification** — on the agnos kernel. The suite passes as an agnos program under mirshi,
  which runs one on a Linux host (1.5.2, by hand), but no run on the kernel exists. The stdlib's `mmap` still
  declines on agnos at cyrius 6.7.24, so a restore's tree stays on the heap there. *Event*: an agnos
  consumer.

---

## Considered and rejected

Recorded so they are not re-proposed. Each was measured, not argued.

- **Clamp `last_fired` on restore to `>= now - CRON_SCAN_WINDOW_SECS`** (audit Rec 4). **A measured
  no-op.** `_cron_count_due` already floors its start, so an ancient watermark and a clamped one scan
  the identical window. The only change would be suppressing `_cron_log_clamp`, a true warning that
  older occurrences are out of reach.
- **A budget on minutes scanned** (audit F8). It rations a cost that can be removed. At 30 ms per
  check it clears about 10 stale entries, a week of checks for 100,000 of them. Day-stepping took one
  stale entry from 26 ms to 30 µs instead ([ADR-0012](../adr/0012-cron-burst-budget.md)).
- **A merge sort** (audit Rec 3). Its scratch buffer leaks on every pass under `alloc()`, and no
  comparator here needs stability ([ADR-0011](../adr/0011-bounded-task-history.md)).
- **Device holds on the wire.** Reservations already record who holds what, so restore replays them
  and snapshots stay as they were ([ADR-0013](../adr/0013-accelerators-are-reserved.md)).

## Out of scope

- Distributed consensus / multi-scheduler coordination (single-scheduler only).
- Live task execution — samay decides placement; kavach executes.
- Timezone / DST support. Everything is UTC; adding a timezone changes the
  on-the-wire JSON and the whole cron model
  ([ADR-0006](../adr/0006-cron-expression-model.md)).
- Making samay thread-safe. Single-threaded **by contract**; an internal lock
  would be false safety while the query API returns interior pointers
  ([ADR-0008](../adr/0008-threading-contract.md)).

> **Pin discipline.** A new item gets a version when it is written down. Event-gated is for things
> this repo cannot make happen, and the event has to be one that actually occurs. Check those on
> every refresh: 1.4.3 found two items still waiting on upstream fixes that had already shipped, and
> aarch64 held behind a trigger with qemu installed.
