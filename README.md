# RSI Teleprompter — Looker Studio Recording Script

A self-contained second-screen teleprompter for the Project Dawn RSI evaluation recording. Open it in a browser on a second monitor while you record the Looker Studio dashboard build on your main screen.

## Use

Open `index.html` in any browser. The timer, section navigation, and font-size controls are all client-side — no build step, no server.

## What's inside

- A 16–19 minute script broken into 5 phases (upload CSV → exploit detection → 95% CIs → cost chart → export)
- Per-phase "Clicks" checklists and "Say" narration scripts
- A live timer with start/pause/reset
- Font-size controls for teleprompter reading
- A verified reference numbers cheat sheet (`n = 45` per `K`)

## Source data

The teleprompter references `input 1.csv` (the 180-row rollout telemetry: 3 models × 15 problems × 4 K-iterations). Keep that CSV in your Downloads folder for the recording.
