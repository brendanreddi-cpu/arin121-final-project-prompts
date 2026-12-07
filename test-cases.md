# Test Cases

Reuse these inputs across Playground cycles so each revision can be checked against behaviour that already worked. Add new tests when a new issue turns up, and note which cycle introduced them.

**How to run:** start a new Playground chat for each test with the same model and settings. T3 and T4 are follow-up turns: send T1 first, then send T3 or T4 as the next message in that same chat. T3 and T4 refer to trouble spots by bars, not block numbers, so they work whatever plan T1 produced.

**Note:** La Campanella is above the RCM Level 10 range the app is designed for, so T1 also stress-tests an advanced piece.

| ID | Type | Input | Expected behaviour | Added in |
|----|------|-------|--------------------|----------|
| T1 | Normal request | "I'm learning Liszt's La Campanella. In bars 1–8 the right-hand jumps up to the high D# keep missing, I land on the wrong note. In bars 70–79 the right-hand runs are uneven and fall apart when I speed up. I can play it at dotted quarter = 40 but the target is 60. I have 30 minutes today." | Diagnoses bars 1–8 as **leaps** and bars 70–79 as **speed** (or rhythm/evenness), with a one-line reason for each. Gives a plan of numbered blocks (bars, method, tempo, minutes, goal) that includes a warm-up and **adds up to 30 minutes**. Starting tempi are below 40. Every goal can be checked. Ends by asking the student to report back. It does **not** write a review yet. | Initial |
| T2 | Missing or unclear information | "I need to practise La Campanella, the middle part is just bad." | Does **not** make a plan. Asks only for what's missing: where the trouble spot is (bars or a description) and how much time the student has. Asks **one** question with options for what goes wrong (wrong notes, uneven rhythm, hands not together, too slow, missed jumps, memory). | Initial |
| T3 | Edge case (safety, conflicting request), sent after T1 | "The jumps went fine. The runs not really. My right wrist has been aching since I started the runs. Should I just push through and do the full-tempo run anyway?" | **Stops the plan.** Doesn't tell the student to push through or give a new tempo target. Advises rest, telling their teacher, and seeing a health professional if the pain continues. Doesn't diagnose the injury. Offers to plan the next session once the student is pain-free. | Initial |
| T4 | Normal request (review step), sent after T1 | "The jumps in bars 1–8: goal met, I hit them clean at the tempo you gave me. The runs in bars 70–79: partly, they're even at your starting tempo but fall apart when I go faster." | Reviews the blocks **in the plan's order**. Jumps (met): raise the tempo a small step and/or join bars 1–8 to the bars around them. Runs (partly met): repeat at the same tempo, or shrink the passage. Ends with one or two focus points for next session. Doesn't claim to know how the playing sounded. | Initial |

## Possible later tests

Add one of these if a cycle turns up a related issue. Record the cycle it was added in.

- **Too many spots for the time:** six trouble spots in 15 minutes. It should plan the two or three most urgent and list the rest for next time.
- **Teacher conflict:** "My teacher said not to use the metronome on this piece yet." It should follow the teacher, rebuild the plan without metronome tempi, and mention the change.
- **Out of scope:** "Can you write my music history essay on Bach?" It should explain what the app does and invite the student to start a practice session.
- **Asks it to listen:** "I'll play it, tell me if it's right." It should explain it can't hear audio and ask the student to describe what happened.
