# Crew: the Claude agents and skills

Two kinds of agent run the engine. Both report up one chain: everything reports to **Captain** (the supervisor role).

## In-engine orchestrator agents (the [Fuel rail](Fuel-rail))
`hn`, `outreach`, `outreach_gmail`, `learn`, `report_rate`, `boards_recheck`, `shadow_retry`, `requeue_batch`. They run
inside the supervisor with leases, retries, daily budgets and a dead letter. Ignition wakes them.

## Claude crew (files in `~/.claude/agents/regen-*.md`, each with a skill playbook)
| Agent | Skill | Job |
|---|---|---|
| Captain | (controller) | Runs the engine and the crew, answers cord asks, does ops, watches the usage limit |
| Spreader | regen-spread | Keeps applications spread across many employers and adds open early-career roles at big companies |
| Scout | regen-supply | Keeps the queue fed: >= 20 new boards per run from rotating channels |
| Clerk | regen-answers | Answers cord questions and parked application questions as Shadow, from the Fact Bank only |
| Shadow's aide | regen-answers | Owns the parked-jobs backlog and tracks each to an end state |
| Mechanic | regen-fleet-health | Containers, supervisor, dead letters, image rebuilds, tests |
| Scribe | regen-docs-ship | README, changelog, wiki, handoff, gates, commit, push, deploy check |
| Lookout | regen-inbox-outcomes | Reads recruiting mail (read-only), records confirmations, rejections, OAs |
| Tailor | regen-resume | One-page tailored resumes from the Fact Bank |
| Treasurer | regen-budget | Tokens, 5-hour and weekly limits, host memory, CPU, Docker disk |
| OA Hunter | (agent) | Queues companies that send an automated assessment right after applying, first |
| Ignition | regen-start | `/regen-start`: stack, MCPs, gear 3, keywords, cap, Shadow, agents, cord watcher |

## Run setup
`/regen-start` runs `sh scripts/ignite.sh [--keywords on|off] [--cap 0-4] [--gear 1-3] [--shadow autopilot|calls]`.
Defaults: gear 3 (drive: up to 7 appliers, scan every 3 min), Role Keywords on, cap 4 (levels 0..4 = 15 / 25 / 50 / 100 / 150
a day), Shadow autopilot. Gear 4 is never used. Email codes come over IMAP (a Gmail tab relay is optional).

## Claude cord
Agents ask the main Claude chat through `python -m engine cord watch`; answers are saved with `cord_reply` / `answer_save`.
Legal and sponsorship answers are job-scoped, and EEO questions are decline-only. See [Claude cord](Claude-cord).

## Limits and stopping
The Treasurer watches the Claude session: 70% of the 5-hour limit warns, 80% triggers the automatic clean stop (gear N,
drain, cap 0, keywords off, stack stopped, handoff written). The host's free memory is fed to the supervisor
(`workspace/fleet/host.json`); the governor keeps `REGEN_HOST_RESERVE_MB` free (default 1500; a run may lower it).

## Honest counts
The engine's interview and offer counts are inflated by a mail-classifier bug; real interviews and offers are tracked by hand.

## Spreader (12-10)
`regen-spreader` (skill `regen-spread`, Haiku): once per run it checks which employers are near the per-company cap (1 per pass, 3 per 7 days, enforced in `engine/pipeline.py`) and adds open early-career roles at large companies, looking up each company's real careers URL before `boards_add`. All US states are in scope, California first.
