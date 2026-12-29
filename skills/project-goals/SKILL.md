---
name: project-goals
description: Use before calling work done, or when reviews never end. Checks work against the measured goals in GOALS.md, or drafts that file for a new project or part.
license: MIT
metadata:
  version: "0.2.0"
---

# Project goals

`GOALS.md` in the project's root folder says what success is, how to check it, and when a review
stops. The owner is the person you work for here.

## No file yet
Draft one to three goals from what the owner asked for:

    Status: draft
    Review rounds: 2 (one round = a review and its fixes)

    ## Families find a toy quickly
    Measure: searches that show the right shelf, out of the same 100 saved searches
    How: run saved-searches.csv on the test page, compare with shelves.csv
    Now: 70 of 100 (2026-05-04)
    Target: 85 of 100
    Limit: searches that show a wrong shelf, 4 at most
    Wrong measure if: families ask at the desk as often as before

- Until you have run "How", "Now" is "not measured". Mark a target you made up "proposed".
- If no honest number exists, use a yes/no check and name the person who judges it.

## Check work
1. Name the goal this work serves. If there is none, say so in one line and skip this check.
2. Run "How" on the same inputs as "Now". If results can vary, run it twice. A change no bigger
   than the gap between runs proves nothing.
3. Report "Now", the new number, the target and the limit, and the command or file behind each.
4. Say one of these:
   - **Met:** the target is reached and the limit holds. If the owner hasn't approved the target,
     say "draft target". Quote "Wrong measure if", so the owner can object.
   - **Not met:** say which number missed.
   - **Not known yet:** the check didn't run, the inputs differ, the result needs time, or "Wrong
     measure if" has happened. Say what is missing.

## End a review
A finding blocks if it:
- misses a target, breaks a limit or breaks what the task asked for, in normal use, or
- could leak or lose data, open a security hole or hurt someone, even if no goal mentions it.

List everything else once, as "later". It starts no new round. After the last round, stop. Give
the owner the open blockers and one recommendation. Stopping is not passing.

## Who changes what
You update "Now". Only the owner changes goals, measures, targets, limits, rounds or saved inputs.
Write `Status: approved <date>` only after the owner tells you yes directly.
