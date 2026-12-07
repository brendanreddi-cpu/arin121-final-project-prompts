# Build Prompt

_The main prompt given to Google AI Studio Build to create the interface. It describes the interface and workflow and says which tested system-prompt instructions govern the AI's responses._

> **Draft. Finish it after Cycle 4.** Paste the full final prompt from `system-prompt-cycle-4.md` where marked, and update the interface details if testing changed the workflow (for example, the plan format).

```text
Build a web app called "Piano Practice Coach". It helps intermediate to advanced piano students (about RCM Level 5-10) plan a focused, timed practice session for the trouble spots in a piece, practise it block by block, report how each block went, and get a review that sets up the next session.

## AI behaviour
Use the system instruction below for every model call. It is the tested version from my Playground development. Do not change its rules, workflow or output format. The interface should support this behaviour, not replace it:
- The app must not generate a plan until the piece, at least one trouble spot and the time available are provided.
- The block minutes in the plan must add up to the time available.
- The app must not show a review until the student submits a report.
- If the student mentions pain, numbness or tingling anywhere, the app stops the session and shows the safety message from the system instruction.

SYSTEM INSTRUCTION:
<<PASTE THE FULL PROMPT FROM system-prompt-cycle-4.md HERE>>

## Screens and workflow (one page, three stages shown in order)

### Stage 1 - Set up the session
- Text field: "Piece" (required), e.g. "Bach Invention No. 8 in F major".
- Selector: "Time available" in minutes (5-120, default 30) (required).
- A list of trouble-spot rows, each with: "Bars from", "Bars to", "What goes wrong" (required), plus optional "Current tempo" and "Target tempo". An "Add trouble spot" button adds rows, and each row has a remove button.
- Optional text area: "Teacher's instructions".
- "Make my plan" button, disabled until the required fields are filled. Show which fields are missing.
- If the AI replies with a clarifying question instead of a plan, show it above the form with a reply box, and send the answer in the same conversation.

### Stage 2 - Practise
- Show the diagnosis at the top, one line per trouble spot.
- Show one card per block, in order. Each card shows block number, minutes, bars, method, tempo and goal, using the plan the AI returned.
- Highlight the current block. Other cards are dimmed but readable.
- Block timer on the current card: start, pause, skip. When it reaches zero, play a short soft chime and move to the next card.
- Optional metronome: a play/stop button on each card that clicks at that block's tempo (use the Web Audio API).
- A small "Change plan" link lets the student ask for a different plan (less time, a different spot). It sends the request in the same conversation and replaces the cards.
- A visible "I have pain or discomfort" button on every card. It sends that message and shows the AI's safety response in place of the cards.

### Stage 3 - Report and review
- Under each card, a report form: "Goal met / Partly / Not yet" (buttons), "Tempo reached" (number), and "What still went wrong" (short text, optional).
- "Submit report" sends all block reports to the AI as one message, in plan order, in the same conversation.
- Show the review in a separate panel below the cards: one section per block, then a highlighted "Next session focus" box.
- Buttons under the review: "Plan my next session" (continues the same conversation), "New piece" (clears everything, back to Stage 1), "Finish" (shows a short summary).

## Design
- Calm, readable design: light background, one accent colour, large clear type, generous spacing.
- Keep the student's input, the plan and the review visually separate.
- Works on a laptop and on a tablet on a music stand: big buttons, readable from about an arm's length.
- No sign-in, no stored personal data. Keep the session in memory only.
```
