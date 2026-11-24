# Fuel rail: the agent orchestrator

The crew that works while you sleep. Every 15 seconds the supervisor kicks the pump and work shoots down the rail:
HN hiring threads at 7 a.m., outreach drafts right after, reply-rate checks, dead boards brought back to life, and
Shadow going back for the jobs it parked. One dispatcher, every agent visible, nothing unbounded.

Code: [`engine/orchestrator.py`](https://github.com/sameernagar-hub/regen-engine/blob/main/engine/orchestrator.py) ·
page: `/orchestrator` (Fuel rail) · tests: `tests/test_orchestrator.py`

## The parts

| Part | What it is |
|---|---|
| **Pump** | The [supervisor](Scale-Out). It is the only writer of `workspace/orchestrator/state.json` and calls `tick()` every 15 s. |
| **Injectors** | The agents. Each has a schedule, a timeout, a retry count, a daily budget and the [Shadow](Shadow) ladder level it needs. |
| **Droplets** | Tasks: one run of one agent. `queued -> leased -> done`, or back to `queued` with backoff, or `failed`. |
| **Valve** | Why a task is `held`: kill switch on, agent paused, ladder level too low, daily budget spent, or backing off. |
| **Sump** | The dead letter. A task that used every attempt lands here instead of looping forever. |

## The agents

| Agent | Fires | Needs | Does |
|---|---|---|---|
| `hn` | daily after 07:00 | supervisor | HN "Who is hiring" boards + contacts |
| `outreach` | daily, after `hn` | supervisor | notes for the week's tier1 / sponsor / startup submissions (nothing sent) |
| `outreach_gmail` | daily, after `outreach`, IMAP only | supervisor | Gmail **drafts** for new HN contacts (never sent) |
| `learn` | every 6 h | supervisor | response rates by lane and ATS |
| `report_rate` | every 12 h | supervisor | interviews and OAs per 100 verified applications |
| `boards_recheck` | daily after 03:00 | supervisor | retry boards marked dead |
| `shadow_retry` | Shadow's plan | level 2 | retry a parked job Shadow can answer in full (30-min cooldown per job) |
| `requeue_batch` | Shadow's plan | level 2 | a batch lost with its container goes back to the inbox |

Scaling appliers stays with the [governor](Gearbox): the orchestrator never touches the fleet size.

## One tick

1. **Requests**: fold operator requests (fire once, pause, resume) from `orchestrator/requests/`.
2. **Reap**: collect finished children; kill one past its lease; requeue leases this supervisor does not own
   (it restarted).
3. **Schedule**: queue every periodic agent that is due (daily agents chain with `after`).
4. **Plan**: turn Shadow's plan (`engine/agents.py`) into tasks; drop ones that left the plan.
5. **Dispatch**: start queued tasks, oldest first, while fewer than `REGEN_ORCH_PROCS` (2) children run; mark the
   rest held with why.
6. **Prune** finished tasks older than 3 days, save atomically.

Retries back off 60 s, 120 s, 240 s... Every transition is audited as a supervisor event (`orch_enqueue`,
`orch_start`, `orch_done`, `orch_retry`, `orch_dead`, `orch_pause`, `orch_resume`).

## Operate it

```sh
python -m engine orch                 # agents, open tasks, last finished ones
python -m engine orch run learn       # fire once on the next stroke
python -m engine orch pause hn        # shut its valve; resume opens it
```

- API: `GET /api/control/orchestrator`, `POST /api/control/orchestrator {"agent", "action": "run"|"pause"|"resume"}`
  (local writes only).
- MCP: `orchestrator_status` (read-only). See [MCP tools](MCP-Tools).
- `REGEN_ORCH=0` turns it off and restores the supervisor's old `daily()` and Shadow's own `agents.act()`.

## Shadow on trial

Shadow earns rungs on the [ladder](Shadow) from its held-out test. The user can put it on **trial** at level 2 to
test job agents live before it is earned: `python -m engine shadow trial 2` (or `off`). The thresholds do not move,
the ladder shows "on trial" next to the earned level, a trial never goes past level 2, and one truthfulness
violation ends it.
