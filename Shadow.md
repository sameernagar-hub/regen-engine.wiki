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

## The page
`/shadow` draws the ignition sequence (a stalled piston, two spark-plug calls, the Shadow cylinder firing, a spark
running down the wire while calls ring), the live switchboard with countdowns and recommendations, who cleared the
forms, Shadow's memory and the policy. A row on desktop, a column on phones; animations respect reduced motion. The
public site acts it out with made-up companies.

Concept credit: the watching-to-autopilot handoff of [Oto.ai](https://github.com/KrishnaJ-bit/Memory_Meets_Motion)
(Memory Meets Motion, 2026), simplified to two calls.

Related: [Truthfulness and safety](Truthfulness-and-Safety) · [Apply engine](Apply-Engine) · [Control room](Control-Room) · [MCP tools](MCP-Tools)
