# Piano Practice Coach: Prompt Development

> **Application name:** Piano Practice Coach

This is the **Prompt Development repository** (Repository 1) for the ARIN 121 final project: an AI application designed with computational thinking, developed and tested as a system prompt in Google AI Studio **Playground**, then turned into an interface with **Build** mode.

## The application

- **What it does:** turns a pianist's piece, trouble spots and available time into a timed practice plan with a goal for each block. After the student practises and reports how each block went, it adapts the next plan.
- **Intended users:** intermediate to advanced piano students (about RCM Level 5–10, or adults at a similar level) who practise alone between lessons.
- **A successful session produces:** a diagnosis of each trouble spot, a session plan that fits the time available (with bars, method, metronome tempo and goal for each block), and a review that sets the focus for next time.
- **What it can't do:** it cannot hear the student play. It works from the student's description, defers to their teacher, and stops the plan if the student reports pain.

## Files in this repository

| File | Purpose |
|------|---------|
| [`system-prompt-initial.md`](system-prompt-initial.md) | First system prompt, written from the Application Design, before any testing |
| [`system-prompt-cycle-1.md`](system-prompt-cycle-1.md) | Full system prompt after Playground development cycle 1 |
| [`system-prompt-cycle-2.md`](system-prompt-cycle-2.md) | Full system prompt after cycle 2 |
| [`system-prompt-cycle-3.md`](system-prompt-cycle-3.md) | Full system prompt after cycle 3 |
| [`system-prompt-cycle-4.md`](system-prompt-cycle-4.md) | Full system prompt after cycle 4 (final tested prompt) |
| [`build-prompt.md`](build-prompt.md) | Main prompt used in Google AI Studio Build to create the interface |
| [`test-cases.md`](test-cases.md) | Test inputs reused across cycles: a normal request, missing or unclear information, and an edge case |

Each `system-prompt-*.md` file holds the **complete** prompt at that stage, not just the changes. The project workbook explains the tests, observations, prompt changes and decisions behind each version.

## Links

- **Published Build app:** _TBD (or see the "Build Publishing Restriction" section of the workbook if publishing needs payment)_
- **Build application code repository:** _TBD (created from Google AI Studio Build → Settings → GitHub)_

## Model and run settings

Recorded once here; changes are noted per cycle in the workbook.

- **Model:** Gemini 4 Hydrogen (`gemini-4-hydrogen`) in Google AI Studio Playground
- **Thinking level:** High
- **Grounding with Google Search:** off (the coach works only from what the student tells it)
- **Temperature / other settings:** defaults
- **Test piece:** Liszt's *La Campanella* (above the RCM 5–10 design range, so it also stress-tests an advanced piece), plus Bach's Invention No. 8 as an in-range regression check

---

_No passwords, API keys or private user information go in this repository._
