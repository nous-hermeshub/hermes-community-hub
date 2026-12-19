---
name: hermes-slow-turns
description: "Diagnose why a Hermes turn took minutes and fix the cause."
version: 1.0.0
license: MIT
platforms: [linux, macos]
metadata:
  hermes:
    tags: [hermes-agent, troubleshooting, latency, context, compression, prompt-size]
    category: diagnostics
---

# Hermes Slow Turns

Use when a user asks why a reply took minutes, why the agent "is taking forever", or after a `/new` cut off a long-running turn. Read the logs first - the cause is almost always prompt size, not the model.

## Steps

1. Pull the per-call lines from `~/.hermes/logs/agent.log` (or the active profile's log). They carry session id, `in=`, `out=`, `latency=`:
   `grep 'conversation_loop: API call' ~/.hermes/logs/agent.log | tail -40 | cut -c1-220`
2. Compare latency at the start vs. end of the session. Latency jumping from seconds to ~2 minutes per call together with `in=300000+` means each round trip carries a huge prompt (cache hits are still high, so this is NOT a cache miss).
3. Count `image_replay: re-attached N earlier image(s)` - every image posted in a session is re-sent with every request. A chat with photos/screenshots stays slow for the rest of its life.
4. Check `tool_executor: tool ... completed (Xs, N chars)` for the other half of the time: iterative vision/OCR calls on crops are one full API round trip each.
5. Check what the user's messages did to the run: a message sent mid-turn appears in the turn UI as `Redirected current run (N min elapsed, iteration k/150)` - it steers and restarts the loop, another full round trip. Advise: let the turn finish, or `/stop` then rephrase.
6. Check compression. `compression.threshold` is a share of the model's context window (default 0.50). On 1M-window models that is 500k tokens - a 330k prompt is only 33 % and never triggers auto-compression, so the chat grows until every call is minutes. Fix: `hermes config set compression.threshold 0.15` (config is reloaded live; `hermes config set` is the only way - the agent may not edit config.yaml with file tools). Per-model overrides exist under `compression.model_thresholds`.
   Note: models with windows below 512K are floored at 0.75, so a low global threshold only hits big-window models.

## What to tell the user

- A model switch does NOT fix slowness - a stronger model on a bloated prompt is slower. The lever is a shorter context.
- One photo topic = one fresh chat (`/new` after the topic is done) so photos and screenshots do not stay in the history.
- Don't chain unrelated topics in one session.
- Bundle small questions into one message; each one costs a full prompt round trip.
- Send cropped screenshots rather than whole phone photos.
- `/new` only loses in-session context. Before saying work was lost, verify what survived on disk: `ls -lt ~/notes/` and the messages of the old session id in `state.db` (the last rows show the last user message and an assistant row "This turn did not complete.").

## Related

- `agent-photo-text-reading` - how to read small print off big photos without burning rounds.
