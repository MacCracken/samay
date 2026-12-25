# samay — Architecture Overview

Single-scheduler, in-memory task scheduler. Pure decision engine: it decides
*what runs where and when*; execution is a consumer's job (kavach).

## Module map (`src/`, dependency order)

| Module          | Owns                                                                 |
|-----------------|---------------------------------------------------------------------|
| `uuid.cyr`      | RFC-4122 v4 task ids (getrandom → hex).                              |
| `types.cyr`     | `ResourceReq` (with how many devices, or what share of one, since 1.5.0, [ADR-0016](../adr/0016-several-devices-or-a-share-of-one.md)), `TaskStatus`, `TaskPriority`, `ScheduledTask`, `NodeCapacity`, `SchedulingDecision`, `PreemptionAction`, `SchedulerStats` + their logic (transitions, can-fit, utilization, reserve/release). `ScheduledTask.reserved_on` names the node whose capacity the task currently holds, distinct from `node_preference` ([ADR-0007](../adr/0007-reservation-lifecycle.md)). Also `samay_init()`. |
| `scheduler.cyr` | `TaskScheduler` — submit/get/cancel, pending ordering, best-fit placement, `schedule_pending`, preemption, stats. |
| `cronexpr.cyr`  | `CronExpr` — standard 5-field cron parse (parse-time validated) + `cron_expr_matches` / `cron_expr_next_after` (Vixie DOM/DOW rule — either field starred => AND both masks, else OR, [ADR-0006](../adr/0006-cron-expression-model.md); names, `@shortcuts`). |
| `cron.cyr`      | `CronScheduler`, `CronEntry`, `CronTaskTemplate` — recurring triggers via `CronExpr` + missed-schedule catch-up/skip policy, `check_due_at`. |
| `training.cyr`  | `SamayTrainMethod`, `TrainingJobTemplate` — training jobs → High-priority GPU tasks. |
| `json.cyr`      | JSON `Serialize`/`Deserialize` for every public type — `#derive(Serialize)` for the all-scalar leaves, hand-written `bayan_json_v_*` codecs for the container types, and the full scheduler+cron snapshot/restore. Fail-closed on malformed input ([ADR-0005](../adr/0005-restore-input-validation.md)). The largest module. |
| `lib.cyr`       | include-only aggregation header (whole-library entry).              |
| `main.cyr`      | in-tree demo (excluded from the dist bundle).                       |

`dist/samay.cyr` is the concatenated bundle (via `cyrius distlib`) that
consumers include.

## Data flow

```
submit_task ─► tasks map (Queued)
                    │
   register_node ─► nodes map
                    │
schedule_pending ──►  reconcile reservations (release anything no longer
                      │                        Scheduled/Running)
                      ├─ sort pending (priority desc, created_at asc, task_id)
                      └─ per task: preferred node → known to fit nowhere? → best_fit
                                     │      (CPU work: nodes without accelerators first;
                                     │       then min utilization, can_fit)
                                     └─ reserve node · task→Scheduled · reserved_on
                                        · SchedulingDecision
complete_task ────►  transition to Completed/Failed ─► release reserved_on
cancel_task ──────►  transition to Cancelled ─► release reserved_on
cron check_due ───►  due entries fire ScheduledTasks ─► submit_task
preempt_if_needed ►  lowest-priority running task whose node would then fit it ─► PreemptionAction
```

A reservation is held while a task is `Scheduled` or `Running`, and it holds any
accelerator the task took as well as its CPU, memory and disk
([ADR-0013](../adr/0013-accelerators-are-reserved.md)): one hold per device, each whole or a share
counted in thousandths ([ADR-0016](../adr/0016-several-devices-or-a-share-of-one.md)). A snapshot records
which devices each task holds, so a restore or a node re-registering with the same hardware puts every
task back on its own devices ([ADR-0018](../adr/0018-a-task-records-its-devices.md)). A node smaller
than what its tasks hold shows its free capacity below zero, so releases give back only what is there
([ADR-0007](../adr/0007-reservation-lifecycle.md)). `complete_task` and `cancel_task`
return it at once. A task finished through a raw transition returns it at the next
`schedule_pending`: reconciliation runs at the head of every pass rather than hooking
the transition, because `scheduled_task_transition` is public — a consumer can
drive a task terminal without calling any scheduler API
([ADR-0007](../adr/0007-reservation-lifecycle.md)).

**A pass only fills nodes.** Between reconciliation and the end of a pass, a placement takes capacity
and nothing gives any back, so a requirement that fit no node earlier in the pass fits none later. The
pass relies on that: it records each requirement that fit nowhere, and the most cpu, memory and disk
free on any node, and refuses what those already rule out without walking the nodes. A placement that
leaves a node with more than it had, which only setters can arrange, resets both. Anything that gives
capacity back during a pass has to reset them too, or decisions change
([ADR-0015](../adr/0015-a-pass-only-fills-nodes.md)).

## Representation notes

All structs are heap pointers (`#derive(accessors)`); **strings are `Str`
(ptr+len), not cstr** — migrated in v0.5.0 because `#derive(Serialize)` could write
nothing else then ([ADR-0003](../adr/0003-str-string-representation.md)). Since cyrius 6.7.10
it writes a `: cstring` field too.
Passing a bare literal where a `Str` is expected compiles and then misbehaves at runtime,
so callers wrap with `str_from(...)`. Timestamps are i64 epoch-ns; optional fields
use `0`/empty sentinels. A task's
accelerator requirement is an ai-hwaccel `REQ_*` constant; a node's accelerator
*availability* is a list of ai-hwaccel device profiles, matched via
`requirement_satisfied()`. See [ADR 0001](../adr/0001-port-representation.md)
and [ADR 0002](../adr/0002-ai-hwaccel-profile-placement.md).

## Concurrency

**samay is single-threaded by contract** — one `TaskScheduler` / `CronScheduler`
per thread, serialised externally if shared. Deliberately no internal lock: the
query functions hand out raw pointers into scheduler-owned structs, so a mutex
would protect the lookup and release before the caller touches what it was
given. Measured, audited, and reasoned through in
[ADR-0008](../adr/0008-threading-contract.md). The one process-global hazard that
bit even callers who honoured the contract was chrono's month table, and since
1.4.1 samay no longer reads it ([ADR-0012](../adr/0012-cron-burst-budget.md)).

## Consumers

All integrated against `dist/samay.cyr`:

- **kavach** — sizes sandboxes from a samay `ResourceReq`
  (`kavach/src/samay_bridge.cyr`). samay decides placement; kavach executes.
- **daimon** — deleted its own duplicated scheduler and consumes samay as
  the single source of truth.
- **stiva** — `stiva cron` runs on samay's `cron_expr_parse` and
  `cron_scheduler_check_due_at`. It runs CRON_SKIP only and stores each job's
  `last_fired` itself, which is why a single fire is never held
  ([ADR-0012](../adr/0012-cron-burst-budget.md)).

None of them restores a snapshot, and none is multi-threaded.
