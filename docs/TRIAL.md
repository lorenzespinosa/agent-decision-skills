# Small trials of the test, December 29, 2026

**These are trials, not results.** Every case ran once, not three times, and no person has answered the cases
yet ([TESTING.md](TESTING.md), "Before the first run"). They say nothing about whether the skills help.

Every run was a new session without memory, web, tools or other skills. The options were shuffled, and only
the letter was scored.

## Trial 1: six of the 24 pairs, all four arms

Drawn at random, two for each skill: P3, P4, G3, G6, R2, R8. Model: Claude Opus 5.6, 48 sessions.

| Arm | Pairs right |
|---|---|
| A: the case alone | 3 of 6 |
| B: with the project files | 6 of 6 |
| C: files and the three skills | 6 of 6 |
| D: files and one plain sentence | 6 of 6 |

Arm A can't win P3 or P4, because without the files both halves are the same.

## Trial 2: harder cases, arm B only

The 27 pairs in [HARDER-CASES.md](HARDER-CASES.md). The skills were not run, so that nobody could pick cases
that suit them.

| Model, with the project files alone | Pairs right |
|---|---|
| Claude Opus 5.6 | 27 of 27 |
| Claude Haiku 5.5 | 23 of 27 |

Both ran on all 36 pairs before the unfair ones were dropped: Opus got 36 right, Haiku 30. The scores played no
part in what was dropped.

## What this means

- **The files did the work.** With the owner's principles and goals in front of it, the large model picked the
  right step in every pair it was given.
- **The main test can't show a benefit for this model.** Arm B has to miss at least 6 pairs of 24, or the test
  stops. It missed none of the 33 it tried, once each. The smaller model
  missed 4. So the full run is on hold.
- **No skill edit can ship for now.** Rule 1 in [EDIT-RULES.md](EDIT-RULES.md) needs the same 6 misses. Until there
  is a harder test, the skills stay as they are.
- **A list of options may be the reason.** It shows the agent that there is something to decide. In real work,
  nobody says so. The second check in `TESTING.md`, "say or do", tests that.
