# Shadow

**Two calls. Then Shadow.** Shadow is your AI delegate inside the engine. When a form stops on a question, the engine
calls you twice; if neither call is picked up, Shadow picks up and finishes the application as you. The engine never
stalls waiting for a person who isn't there.

```
 parked on a question ──► call 1 ──(ring_min)──► call 2 ──(ring_min)──► Shadow picks up ──► retried, answered as you
                             └────── you pick up (answer it, or press Pick up) ──────► the job waits for you
```

## The policy
- **Shadow and you are the same person to the gates.** An answer Shadow gives carries the weight of one you typed
  (`answers.save(..., by="shadow")`). Legal and sponsorship answers stay on that one job, exactly as yours do from the
  Needs you page. Every answer is logged with its source, so you can always tell yours from Shadow's.
- **Shadow stays truthful.** It answers from your presets, your Fact Bank and what can be derived from them (dates,
  the market-rate salary, the nearest true "how did you hear" option). Where nothing on file settles a question, it
  gives the honest answer ("No" to "have you used X?") or none; it never invents experience, a credential or a fact
  to clear a screen.
- **Shadow never touches a CAPTCHA** or a bot check, and declines every EEO question. Those jobs are filled up to
  the check and wait on the [Desk](Control-Room).
- **Shadow never speaks for you about AI** (12-22). "Did you use AI?" and questions marked "do not use AI" wait for you.
  Shadow, the crew and the drafting code are refused; only text you typed for that one job goes in, word for word, and it
  is never reused on another job.

## Recommend, remember, learn
1. **Recommends at call 1.** For each open question Shadow writes down what it would answer: your earlier answer,
   else its memory, else the engine's draft as Shadow. The ringing line on `/shadow` shows "Shadow recommends", so
   you can answer differently while the calls ring.
2. **Uses it after two calls.** Nobody picks up: the recommendations become answers (source `shadow`) and the job is
   retried with `shadow: true`, so the runner answers the remaining questions as you.
3. **Remembers.** `profile/shadow_memory.json` keeps every question it has seen, the answer and who gave it. The
   answer is also in the answer bank, so the same wording is filled on the next form with no draft.
4. **Learns.** Every 5 minutes each remembered answer's record is recomputed from the ledger: submitted, parked
   again, rejected, moved forward (OA, interview, offer). Your answers always replace Shadow's, and corrections are
   counted. An answer used 3 times without a submit is marked weak.

## Modes
| Mode | What happens | CLI |
|---|---|---|
| `calls` (default) | two calls, then Shadow | `python -m engine shadow calls 5` |
| `always` | Shadow answers on the form itself; nothing parks (the old `draft on`) | `python -m engine shadow always` |
| `off` | calls ring, Shadow never picks up | `python -m engine shadow off` |

`ring_min` (default 5) is the time between parking, call 1, call 2 and Shadow's pickup.

## The supervisor knows who answered
Every application event carries `answered_by`: `you`, `shadow` or `engine` (presets, the answer bank and rules
alone). `shadow.oversight()` (the last 24 h by source, lines ringing, pickups) is on the supervisor heartbeat and in
`supervise --status`; `/shadow` shows the same numbers as bars.

## How it runs
One small timer, no network calls: `engine/shadow.py` `tick()` runs every 30 s in the answers container. It looks
only at jobs parked in the last 48 h on a question (never a human check), hands at most 15 jobs to Shadow per tick,
and retries go through the current title filter. State: `workspace/shadow_calls.json`; every transition is a
`shadow` event. API: `GET/POST /api/shadow`, `POST /api/shadow/pickup {url, who}`.

## The brain (11-07)
Shadow answers from five strategies and takes the most confident answer, or abstains (`engine/shadow_brain.py`):

| Strategy | What it uses | Raw score |
|---|---|---|
| bank | your approved answer whose pattern matches | 1.00 |
| memory | what Shadow answered for this exact wording before | 0.90 |
| neighbor | your answer to the most similar question (TF-IDF cosine, floor sigma) | the cosine |
| engine | presets, rules, derived facts and Fact Bank drafts | 0.75 |
| yesno | the Fact Bank yes/no policy | 0.60 |

Confidence = raw score x reliability, where reliability is a Beta posterior per (strategy, question type: yes/no,
what/which, open), shrunk toward the strategy-wide value. A shape check lowers a paragraph given to a short factual
question and a bare Yes/No given to a what/which question. Strategies that agree vote together (noisy-OR:
1 - prod(1 - c)). Below the gate tau (capped at 0.6 since 12-10, `REGEN_SHADOW_TAU_MAX`; wrong-answer cost 1.5) Shadow abstains and the job waits for you. A human check or a fact only you know
gets no candidate from any strategy.

**Training and testing.** The gold set is every answer you typed (answers.json sources "web app" / "user"), minus
notes to the engine ("retry", "draft"). A fixed 80/20 split by hash. Reliabilities and the thresholds tau / sigma are
fitted on the train split only, leave-one-out, with utility = right - 3 x wrong (a wrong answer to an employer costs
more than a parked job). The test split is scored once, with its answers hidden from every strategy. Runs append to
`workspace/shadow_eval.json`; the answers container retrains hourly. Live feedback moves the reliabilities between
runs: a form Shadow got through counts for its strategy, a job that parked again or an answer you corrected counts
against it. First runs on 11-07 (85 train, 19 test): precision 0.60 -> 0.80 at 26% coverage after answer
canonicalisation, the shape check, noisy-OR voting and per-type reliability; 0 truthfulness violations. The engine's
yes/no policy matched your own answers only ~35% of the time (it says Yes only when the Fact Bank backs a claim), so
Shadow now leans on your bank and similar answers first.

`python -m engine shadow train | ladder | ask <question> | agents`; API `GET /api/shadow/brain`, `POST /api/shadow/train`,
`GET /api/shadow/agents`.

Since 11-23 the [Fuel rail](Fuel-rail) orchestrator runs the actions Shadow plans (retry a parked job, requeue a lost
batch), each gated by the ladder. The user can put Shadow on **trial** at level 2 (`python -m engine shadow trial 2|off`)
to test job agents before the rung is earned; the thresholds don't move and one violation ends the trial.

## Modes
`autopilot` (11-07): no calls; Shadow answers on the form itself and picks up parked jobs at once, abstaining when unsure.
`calls`: two calls to you, then Shadow. `always`: inline answers with calls kept for leftovers. `off`: only you.

## Vision map: from answering to owning the engine
Ownership moves from the supervisor to Shadow one rung at a time. Answering is granted by your mode; every rung above
it opens only from the held-out test and the live record, never by hand, and one truthfulness violation closes them all.

```mermaid
flowchart LR
  L0[L0 Observe] --> L1[L1 Answer<br/>as you, abstains when unsure]
  L1 --> L2[L2 Job agents<br/>retry / requeue / skip its jobs]
  L2 --> L3[L3 Applier agents<br/>scale + balance in gear limits]
  L3 --> L4[L4 Service agents<br/>restart / update containers]
  L4 --> L5[L5 Owner<br/>create / update / delete agents]
  L5 --> N[Nested agents<br/>sub-agent per applier and job,<br/>sub-sub-agent per question]
```

| Level | Owns | Needs (all of them) |
|---|---|---|
| L1 Answer | questions, as you | your mode (calls / autopilot) |
| L2 Job agents | retry, requeue, skip its own parked jobs | >= 20 held-out questions, test precision >= 0.90, 0 violations |
| L3 Applier agents | appliers' count and balance, inside the gear's limits and a memory cap | >= 40 test, >= 0.95, 30 live answers, <= 5% corrected, 10 forms through |
| L4 Service agents | restart and update containers | >= 60 test, >= 0.97, 100 live answers, <= 3%, 25 forms, 7 clean days |
| L5 Owner | create, update, delete, scale, balance every agent | >= 100 test, >= 0.98, 300 live answers, <= 2%, 100 forms, 30 clean days |

**The agent graph** (`engine/agents.py`) is computed from the engine's real workers: Shadow at the root; applier
agents (one per container) with job agents (one per job in the claimed batch) and question agents (one per open
question); parked jobs with their question agents; service agents. Each node shows its owner today. `plan()` lists
what Shadow would do now (retry a job it can fully answer, requeue a lost batch, scale appliers) and marks each action
allowed or locked; `act()` runs only the allowed ones. At L3 the supervisor takes Shadow's balance (one applier per 3
jobs, capped so the host keeps 1.5 GB free). The /shadow page shows the vision map, the agent graph, how Shadow
decides, and the training ground with its precision curve.

## The page
`/shadow` draws the ignition sequence (a stalled piston, two spark-plug calls, the Shadow cylinder firing, a spark
running down the wire while calls ring), the live switchboard with countdowns and recommendations, who cleared the
forms, Shadow's memory and the policy. A row on desktop, a column on phones; animations respect reduced motion. The
public site acts it out with made-up companies.

Concept credit: the watching-to-autopilot handoff of [Oto.ai](https://github.com/KrishnaJ-bit/Memory_Meets_Motion)
(Memory Meets Motion, 2026), simplified to two calls.

Related: [Truthfulness and safety](Truthfulness-and-Safety) · [Apply engine](Apply-Engine) · [Control room](Control-Room) · [MCP tools](MCP-Tools)
