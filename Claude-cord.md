# Claude cord: the agents ask your AI

A two-way line between the engine's agents and your Claude session, at zero API cost. The agents ask when they are
stuck, and Claude answers from your Fact Bank. The answer goes back through the same truth policy as every other
answer.

Code: [`engine/cord.py`](https://github.com/sameernagar-hub/regen-engine/blob/main/engine/cord.py) ·
page: `/cord` · tests: `tests/test_cord.py`

## Who asks

| From | Kind | When |
|---|---|---|
| [Shadow](Shadow) | `question` | It abstains on a form question (no Fact Bank entry it trusts). The ask carries the job and the question. |
| Supervisor | `problem` | A new fleet problem appears (an applier down, a stuck batch). |
| [Fuel rail](Fuel-rail) | `dead_letter` | A task used every attempt and landed in the sump. |

There is one open ask per key: a repeat while the first is still open does nothing. Asks older than 3 days drop off
the open list.

## How Claude answers

| Step | How |
|---|---|
| Watch | `python -m engine cord watch [seconds]` prints each new open ask once. The Claude session runs it under a Monitor, so an ask wakes the chat instead of waiting for you. |
| Read | MCP `cord_asks`: the open asks and the last replies. `python -m engine cord list` does the same in a shell. |
| Reply | MCP `cord_reply(id, answer)`. A `question` with a job is saved through the answer bank **as Shadow**, so the job retries with it. For a problem or dead letter, the reply says what was done. |

The reply follows the same rules as `answer_save`: Fact Bank or presets only, legal and sponsorship answers stay on
that one job, EEO questions are decline-only, and nothing is invented. A refused answer leaves the ask open. If no
truthful answer exists, Claude replies "no truthful answer on file" and leaves the question for you.

## In the control room

`/cord` shows the open asks (kind, from, job, text, age) and the recent replies, refreshed every 5 seconds, next to
the [Ignition](Ignition) switches. The page is read-only: replies go over MCP only, so the answer policy lives in
one place and a browser can't get around it.

## Files

`workspace/cord/asks.jsonl` and `workspace/cord/replies.jsonl`: append-only JSON lines. An open ask is an ask with no
reply. GET `/api/control/cord` returns `{open, replies, ignition}`.
