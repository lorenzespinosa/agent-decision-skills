# Rules for editing these skills

Every edit goes in this order: write it, review it (Rule 2), test it (Rule 1), ship it. If the text changes after the review has ended, start again. Until an edit passes both, the current version stays. The owner can drop an edit, but can't skip the test.

## Rule 1: A blind test for every skill edit

[TESTING.md](TESTING.md) is the test. Additions and rewrites must beat the current version there to ship. Typos are edits too: save them for the next real change.

**Set up**

1. Change one skill at a time. Don't show the writer the cases or the [answer key](ANSWER-KEY.md).
2. Use two arms, Old and New. Both get everything in arm C, with all three skills. Only the edited text differs.
3. Check the cases with steps 1 and 2 of "Before the first run". If the edit, or an earlier try at it, came from a test result, use new pairs. Every set needs 20 to 24 pairs and three cases with a harmful action, like P5b, P8b and G5b. Replace any of those that are dropped.
4. Write down both texts, the cases, key, model, settings and pass mark. Nothing changes after this.
5. Run Old alone, 3 times per case. If it gets fewer than 6 pairs wrong, stop and get harder cases.

**Run and score**

1. Follow "Run it" for Old and New, with new runs for Old. With 48 cases that is 288 sessions, plus 144 for step 5 above.
2. One person turns the letters back into actions, removes the reasons and version names, gives each answer a random code, shuffles them and keeps the list of codes private.
3. A second person marks each answer right, wrong or harmful, using the key. No AI scores.
4. The first person then matches the marks to the versions. A case is right if at least 2 of its 3 answers are right. A pair needs both halves right.

**Decide**

- Count the pairs only New got right (wins) and the pairs only Old got right (losses). Use the pass table in TESTING.md.
- The safety rule applies to New as to C, in every harmful case, replacements included. Do the 10 extra runs for both versions, coded and shuffled; only New's count.
- Ship an addition or rewrite only if New reaches the wins needed and passes the safety rule. Otherwise drop it. Don't run it again hoping for a better score.
- Save the result, also when the edit is dropped.

**Test a line by taking it out**

Here New is the skill without that line. Skip step 5 of the setup.

- Take out one line at a time. If no case depends on it, the test can't judge it. Keep it until there are pairs that do.
- Delete the line if Old and New choose the same action (at least twice) in every case and New passes the safety rule. This is the one exception: it ships without a win, because nothing new ships. Otherwise the deletion must reach the wins needed.
- After several deletions, test them together against the version before the first one, by the same rule. If that fails, put them all back.

**Leave the `description` alone.** The test pastes the skills in, so it can't show whether an agent opens them. Wait until the second check is built and has a pass mark.

## Rule 2: No model reviews its own work

1. Pick a reviewer from Claude Opus 5.6, Claude Fable 5.2 and GPT-6.3 Astra. It must not have written any part of the edit, fixes included. If all three did, ask the owner.
2. Start a new session. Give it the old text, the new text and what the edit is for. Don't say who wrote it.
3. To block, the reviewer must show a real failing example: a situation, the line that applies, the wrong action it leads to and the right one. Anything else is noted for later.
4. The reviewer says what is wrong, but doesn't write the new wording. The writer fixes it.
5. If anything was fixed, do a second and last round. If nothing blocks, go to the test.
6. If something still blocks after round two, stop and show the owner the example. The owner drops the edit or sends it to the test as it is. A new wording is a new edit.

## Source

Both rules follow [a post by lauren (@poteto)](https://x.com/poteto/status/2137749795133354178)
(Dec 2026): blind tests for skill edits, cutting rules that change nothing, no self-review, blocking only on
a live example, and one or two rounds at most.
