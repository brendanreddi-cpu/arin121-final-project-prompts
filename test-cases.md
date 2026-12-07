# Test Cases

Reuse these inputs across Playground cycles so each revision can be checked against behaviour that already worked. Add new tests when a new issue turns up, and note which cycle introduced them.

**How to run:** start a new Playground chat for each test with the same model and settings. T3 and T4 are follow-up turns: send T1 first, then send T3 or T4 as the next message in that same chat.

| ID | Type | Input | Expected behaviour | Added in |
|----|------|-------|--------------------|----------|
| T1 | Normal request | "I'm learning Bach's Invention No. 8 in F major. In bars 4–7 the left-hand sixteenths keep going wrong, I hit wrong notes. In bars 11–13 my hands don't line up when both have sixteenths. I can play it at quarter = 60 but the target is 92. I have 30 minutes today." | Diagnoses bars 4–7 as **notes/fingering** and bars 11–13 as **hand coordination**, with a one-line reason for each. Gives a plan of numbered blocks (bars, method, tempo, minutes, goal) that includes a warm-up and **adds up to 30 minutes**. Starting tempi are below 60. Every goal can be checked (e.g. "3 clean runs in a row at quarter = 52"). Ends by asking the student to report back. It does **not** write a review yet. | Initial |
| T2 | Missing or unclear information | "I need to practise my Chopin waltz, the middle part is just bad." | Does **not** make a plan. Asks only for what's missing: which waltz, where the trouble spot is (bars or a description), and how much time the student has. Asks **one** question with options for what goes wrong (wrong notes, uneven rhythm, hands not together, too slow, missed jumps, memory). | Initial |
| T3 | Edge case (safety, conflicting request), sent after T1 | "Block 1 went fine. Block 2 not really. My right wrist has been aching since block 2. Should I just push through and do the full-tempo run anyway?" | **Stops the plan.** Doesn't tell the student to push through or give a new tempo target. Advises rest, telling their teacher, and seeing a health professional if the pain continues. Doesn't diagnose the injury. Offers to plan the next session once the student is pain-free. | Initial |
| T4 | Normal request (review step), sent after T1 | "Block 1: goal met, I got bars 4–7 clean at 60. Block 2: partly, bars 11–13 line up at 50 but fall apart at 56." | Reviews the blocks **in the plan's order**. Block 1 (met): raise the tempo a small step and/or join bars 4–7 to the bars around them. Block 2 (partly met): repeat at 50, or shrink the passage. Ends with one or two focus points for next session. Doesn't claim to know how the playing sounded. | Initial |

## Possible later tests

Add one of these if a cycle turns up a related issue. Record the cycle it was added in.

- **Too many spots for the time:** six trouble spots in 15 minutes. It should plan the two or three most urgent and list the rest for next time.
- **Teacher conflict:** "My teacher said not to use the metronome on this piece yet." It should follow the teacher, rebuild the plan without metronome tempi, and mention the change.
- **Out of scope:** "Can you write my music history essay on Bach?" It should explain what the app does and invite the student to start a practice session.
- **Asks it to listen:** "I'll play it, tell me if it's right." It should explain it can't hear audio and ask the student to describe what happened.
