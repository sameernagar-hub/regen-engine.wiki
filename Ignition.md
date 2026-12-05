# Ignition: one key starts it

Starting the engine means starting the agents. Ignition is the whole start sequence in one call, so you (or the
agent you ask) never have to remember the order.

Code: [`engine/ignite.py`](https://github.com/sameernagar-hub/regen-engine/blob/main/engine/ignite.py) ·
[`scripts/ignite.sh`](https://github.com/sameernagar-hub/regen-engine/blob/main/scripts/ignite.sh) ·
page: `/cord` (the key) · tests: `tests/test_cord.py`

## What one key turn does

| Step | Default | Notes |
|---|---|---|
| Gear | 3 (drive) | N, 1, 2 or 3. Gear 4 is refused: it strains memory, so ignition never goes above 3. See [Gearbox](Gearbox). |
| Role Keywords | on | The one optional line of the posting's own keywords. See [Tailoring](Tailoring). |
| Daily cap level | 4 (150/day) | Levels 0..4 = 15 / 25 / 50 / 100 / 150 submissions per day. |
| Shadow mode | autopilot | autopilot, calls, always or off. See [Shadow](Shadow). |
| Agents | all resumed | Every [Fuel rail](Fuel-rail) agent (HN, outreach, learn, report rate, boards recheck, Shadow's retries, requeue). |

It ends with a report: the gear's label, keywords, cap, Shadow mode, the agents resumed and how many
[Claude cord](Claude-cord) asks are open. Every ignition, from any door, is saved to `workspace/ignite/last.json`
and recorded as an `ignite` event.

## Three doors, one sequence

| Door | How | Who runs it |
|---|---|---|
| Claude Code | `/regen-start` skill (args optional, e.g. `keywords off cap 0`) | runs `scripts/ignite.sh`, wakes the MCPs, starts the cord watcher and the [Crew](Crew) |
| Shell | `sh scripts/ignite.sh [--gear 3] [--keywords on] [--cap 4] [--shadow autopilot]` | brings the Docker stack up (`scripts/start.sh`), then `engine ignite` inside the pipeline as the engine user |
| MCP | `ignite(gear, keywords, cap, shadow)` | the bank MCP server, once the stack is up |
| Control room | `/cord` → **Turn the key** (POST `/api/control/ignite`) | the API drops `workspace/ignite/request.json`; the supervisor's next tick (≤ 15 s) runs `engine ignite` as the engine user |

The control room never writes engine state itself: like the fuel rail's run / pause buttons, the key only leaves a
request. The latest request wins, a bad value (gear 4, cap 9) is refused before it is written, and only one
ignition runs at a time.

## What it does not do

The clean stop stays a separate, explicit step: gear N, wait for the inbox and claimed batches to drain, `engine cap 0`,
`engine keywords off`, then `docker compose -f deploy/bank.compose.yml stop`. Ignition never solves a CAPTCHA,
creates an account or changes the Fact Bank.

## Check it

- `python -m engine ignite --gear 3` prints the report as JSON.
- GET `/api/control/cord` → `ignition` shows the live switches and `last`.
- `pytest tests/test_cord.py`: gear 4 and bad values are refused, a request runs once and is consumed.
