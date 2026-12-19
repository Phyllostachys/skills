# Log and state files

Two plain Markdown files the user reads and sometimes hand-edits, synced across devices:
- **`coach-me-log.md`:** training log, **newest entry at the top**.
- **`coach-me-state.md`:** current numbers, under about 40 lines.

## Finding and syncing
- Look in the current working directory, then any folder the user names. Missing files: offer to create them from the templates below.
- No file access (e.g. a browser chat): say so in one line, ask the user to paste the state file and the newest 5-10 log entries, and return each new entry and state update as a copy-paste block.
- Git repository: `git pull` before reading when safe; after writing, offer to commit and push, and push only when the user agrees. On a merge conflict, show it and ask.

## Writing rules
- Insert each new entry directly below `<!-- NEWEST ENTRIES GO BELOW THIS LINE -->`. Existing entries keep their order; corrections are made in place and marked `(edited YYYY-MM-DD)`.
- Read only the marker and the newest 10-20 entries, unless the user asks for history or trends. The microcycle audit needs only that microcycle's entries.
- One Markdown entry per session, editable in a plain text editor. Convert to JSON only on request (still newest first, one object per session).
- Update the state file after every logged session.

## Log template
```markdown
# coach-me log
Newest entries at the top. Add new entries directly below the marker line.

<!-- NEWEST ENTRIES GO BELOW THIS LINE -->
```

## Entry formats (values are examples)
Regular session: heading with date, cycle day, DUP day type, minutes; one bullet per exercise, fields separated by ` | `.
```markdown
## 2026-12-04 | D3 | heavy | 26 min
- Weighted pull-up | BW 190 + 45 = 235 | 5,5,4 | RIR 1
- SSB squat | 225 lb (87.5/side + 50 lb bar) | 5,5,5 | RIR 2
- Pinch machine | 42.5 lb | 6,6,5 | +0.5 lb jump
- Hammer curl | 7.85 + 15 = 22.85 per hand | 12,11,10 L; 12,12,10 R | RIR 2 | elbow ok
- Grip Globe | supination R | 10 lb | 10,10,9
- Notes: sleep poor, no stick time, forearm fine
```

WOW: heading with date, `WOW`, format, minutes; bullets for exactly what the user describes. Indexed by date only; it does not advance the queue.
```markdown
## 2026-11-27 | WOW | EMOM 12 min | 12 min
- Exercises and order: ...
- Bells (kg): ...
- Rounds or reps: ...
- Participants: 5 | RPE 8
```

## Field rules
- **Weighted dips/pull-ups:** `BW <bw> + <added> = <total>`, reps per set. Re-confirm BW each microcycle and when it changes. Track best total load per rep range; report total/BW as relative strength when useful.
- **RIR:** `RIR <n>` on every main set.
- **Barbell:** total and plates per side (45 lb straight bar, 50 lb SSB).
- **Kettlebells:** bell(s) in kg, stance, side (L/R). **Sandbags:** bag in lb.
- **Hammer curl / wrist extension:** `7.85 + <plates> = <total>` per hand, reps per set per side, RIR, elbow and forearm note with any pain location.
- **Pinch machine:** plate load (lb), reps or hold seconds, jump size (0.5 or 0.25 lb).
- **Grippers:** name and rating (lb), full closes per hand, negatives or partials on the next gripper, holds.
- **Grip Globe:** direction, side, load (lb), reps x sets.
- **Jefferson curl:** phase, variation, load (BW; dumbbell `7.85 + <plates> = <total>`; kg bell; or barbell total and plates per side, Zercher), reps per set, RIR or technical failure, depth note (e.g. fingertips past toes, deeper or tighter than last time). Bands: which band and setup. L-sits: seconds per set and assistance.

## State template
```markdown
# coach-me state
Updated: YYYY-MM-DD
- Cycle day / microcycle length:
- Volume ramp stage (1-3, or step-back):
- Last microcycle volume: hard sets per pattern; tonnage for dips, pull-ups, SSB squat, deadlift
- Bodyweight (lb), date:
- Last WOW:
- Last sandbag get-up:
- Tracks (load, rep target, DUP day type):
  - Weighted dip:
  - Weighted pull-up / chin-up:
  - SSB squat:
  - Deadlift / RDL:
  - Yates row:
  - Kettlebell tracks:
  - Hammer curl (per hand, reps):
  - Wrist extension:
  - Pinch machine (load, ladder stage, jump size):
  - Grippers (working gripper, closes per hand): HG 200 (88), 2-5 closes as of 2026-11-30; HG 100 for warm-up or poor-recovery days
  - Grip Globe (per direction and arm):
- Jefferson curl: phase, phase start date, load and rep target, depth note:
- Forearm/elbow: mild dorsal forearm pain near the elbow after stickhandling (2026-11-30); latest status and stick time:
```
