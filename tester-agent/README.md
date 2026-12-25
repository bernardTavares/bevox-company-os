# tester-agent

> HOST-LOCAL, NEVER COMMITTED. L1 hub-dispatch that validates tasks in
> `testing` (5 deterministic invariants + LLM checks per AC) and decides:
>
> - `testing → done` (auto, all ACs pass)
> - `testing → in_progress` blocked `test_failed: <ac>` (≥1 AC fails)
> - `testing → in_progress` blocked `test_inconclusive: <reason>` (≥1 AC without evidence)
> - **Proposes** `testing → rejected` via exit 3 (Bernard `--commit` only)

Spec: `bevox-knowledge/35_specs/2026-04-19-e10-tester-agent.md`
Playbook: `bevox-knowledge/20_architecture/agents/tester-agent.md`

## Basic operation

```bash
vox tester check <task-id>                                  # runs prechecks + LLM checks; applies the decision
vox tester check <task-id> --no-act                         # dry-run: writes the test_run JSON, does NOT move the kanban
vox tester recheck <task-id>                                # re-validates after a manual edit; new seq
vox tester results [--all|--failed|--inconclusive|--proposed-rejection]
vox tester show <task-id>                                   # or <test-run-id>
vox tester reject-task <task-id> --reason "<category>: ..." --commit
```

## Exit codes

- `0`: done auto OR returned to in_progress (blocked test_failed/inconclusive)
- `1`: invalid input (TASK_NOT_FOUND, INVALID_REJECT_CATEGORY)
- `2`: infrastructure precheck failed (no log, no AC)
- `3`: TESTER_PROPOSES_REJECTION (structural fail; Bernard --commit)

## Auto-invoke

The dispatcher invokes the tester automatically ONLY in foreground mode:

```bash
vox dispatcher next --launch --foreground             # auto-invokes the tester after the auto-move to testing
vox dispatcher next --launch --foreground --no-tester # foreground WITHOUT the tester (debug)
vox dispatcher next --launch                          # detached (default): does NOT invoke the tester
```

In detached mode, Bernard runs `vox tester check <id>` manually afterwards.

## Troubleshooting

**`PRECHECK_FAILED: execution_log_missing`**: the dispatcher didn't write a log
OR it was cleaned up. Check `~/.openclaw/dispatcher-agent/executions/<id>.log`.

**`PRECHECK_FAILED: acceptance_criteria_empty`**: the scrum-master didn't
fill the AC in the dispatch_payload. Check the original plan.

**`PRECHECK_FAILED: clarification_escalation_open`**: a clarification is
pending. Resolve it (override/reject-task) before running the tester.

**`test_inconclusive`**: ambiguous AC OR incomplete log. Bernard inspects;
options: `tester recheck` after an edit, `dispatcher relaunch`, manual
override via `kanban task move done --actor bernard`.

**`exit 3 TESTER_PROPOSES_REJECTION`**: structural fail. Read
`escalations/<test-run-id>.md`; decide on `tester reject-task --commit`.

## Canonical spec

- `bevox-knowledge/35_specs/2026-04-19-e10-tester-agent.md`
