<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Agent decision skills: what your agent decides, and what it asks you" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-0f6b4f"></a>
  <img alt="Version 0.2.0" src="https://img.shields.io/badge/version-0.2.0-0f6b4f">
  <a href="docs/TESTING.md"><img alt="Benefit: not measured yet" src="https://img.shields.io/badge/benefit-not%20measured%20yet-9a4a08"></a>
  <img alt="Works with Claude Code, Codex and Hermes Agent" src="https://img.shields.io/badge/for-Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20Hermes-52635d">
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#start">Start</a> ·
  <a href="examples/">Examples</a> ·
  <a href="docs/TESTING.md">Test plan</a> ·
  <a href="#questions">Questions</a>
</p>

Three short skills that let an AI agent make more choices on its own, and tell it when it still has to ask. You write down your trade-offs and goals once. The agent uses them, shows which one decided, and brings you the rest.

| Skill | Question it answers | File in your project |
|---|---|---|
| [**design-principles**](skills/design-principles/SKILL.md) | Which option would you pick? | `PRINCIPLES.md`, `DECISIONS.md` |
| [**project-goals**](skills/project-goals/SKILL.md) | Is it done, and does it work? | `GOALS.md` |
| [**empirical-research**](skills/empirical-research/SKILL.md) | Is this idea worth building? | `docs/research/` |

## How a choice gets made

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/choice-dark.svg">
  <img alt="1. Did you already decide this, or say yes to this exact step? Then do that. 2. Is it on the ask-first list? Then ask, and recommend one option. 3. Does an approved principle clearly favor one option? Then choose it and tell you in one line. 4. Can it be undone cheaply, with nobody outside seeing it? Then choose it and tell you in one line. Otherwise, ask you." src="assets/choice-light.svg" width="100%">
</picture>

**Ask first** covers publishing, contacting other people, changing a live system, spending money, deleting for good, logins and keys, and legal, medical or safety decisions. No principle can approve those.

Every principle also has a warning sign. If the sign has shown up, the agent stops using that principle and asks you:

```markdown
1. Choose a late answer over a wrong promise, because customers plan around the delivery date.
   Rejects: guessing a date from last week's stock.
   Wrong if: more than 10 customers in a month complain about waiting.
   Source: owner's correction, 2026-02-11. Look again: 2026-06-02.
```

This one is from the [invented plant shop](examples/), which also shows a principle that had to change and an idea that failed its first test.

## Install

The skills are plain Markdown. There are no scripts, and nothing connects to the internet. Get the files, and read them before you use them:

```sh
git clone https://github.com/lorenzespinosa/agent-decision-skills.git
cd agent-decision-skills
```

Then copy the three folders for your agent.

**Claude Code**

```sh
mkdir -p ~/.claude/skills && cp -Rn skills/* ~/.claude/skills/
```

**Codex**

```sh
mkdir -p ~/.agents/skills && cp -Rn skills/* ~/.agents/skills/
```

**Hermes Agent**

```sh
mkdir -p ~/.hermes/skills/decide && cp -Rn skills/* ~/.hermes/skills/decide/
```

`-n` keeps any file that is already there. To update from an older version, delete the three old folders first.

> [!TIP]
> An agent doesn't always open a skill on its own. If yours doesn't, add this to `AGENTS.md` or `CLAUDE.md`:
>
> *Before asking me to choose, use design-principles. Before calling work done, use project-goals. Before building a new idea, use empirical-research.*

## Start

1. **Principles.** Ask your agent: "Use design-principles to draft PRINCIPLES.md from decisions I already made here." One principle is enough to start.
2. **Goals.** Ask: "Use project-goals to draft GOALS.md. Measure what you can, and write 'not measured' for the rest."
3. **Approve.** Correct both files, then tell the agent that you approve them. Until you do, they are advice only.
4. **Ideas.** When a new one comes up, ask: "Use empirical-research on this before building it."

## Does it help?

> [!IMPORTANT]
> Nobody knows yet. In two [small trials](docs/TRIAL.md), a large model got every case right with only the project files, so those cases can't show if the skills add anything. The [test](docs/TESTING.md) is on hold until it is harder.

It compares an agent that has only your files with one that also has the skills. The results will be added here, good or bad. If the files do just as well alone, the skills aren't worth installing.

**You can help.** The test needs two people who haven't read the skills to answer its cases before the first run. If that's you, [open an issue](https://github.com/lorenzespinosa/agent-decision-skills/issues) to say so, and don't open the skills or the answer key.

## Questions

<details>
<summary><b>Why skills, and not the default way of working?</b></summary>
<br>

Careful habits can be the default. Your trade-offs can't, because the next owner has different ones. The files hold your trade-offs. The skills are the steps for using, checking and repairing them.

</details>

<details>
<summary><b>When don't I need them?</b></summary>
<br>

- Your agent already makes these choices well from its instruction file.
- The project is small, and answering a question costs you less than keeping these files up to date.

</details>

<details>
<summary><b>What if a principle is wrong?</b></summary>
<br>

Its warning sign and its "Look again" date are there to catch that. If you overrule a principle twice, the agent proposes a new wording. A wrong principle still goes unnoticed if nobody opens the file, or if the warning sign was badly chosen. And if your past choices were mistakes, the agent will repeat them.

</details>

<details>
<summary><b>Can this stop an agent from doing something?</b></summary>
<br>

No. It is written guidance, not a lock. Keep your agent's own permission settings on.

</details>

<details>
<summary><b>What if a project has several owners?</b></summary>
<br>

Agree on one person who approves the principles and goals.

</details>

<details>
<summary><b>How do I remove them?</b></summary>
<br>

Delete the three folders, and the line in `AGENTS.md` or `CLAUDE.md` if you added it. Your project files stay.

</details>

## Credits

- **The idea** of these three skills, and their names, come from [a post on X by lauren (@poteto)](https://x.com/poteto/status/2137630422595231887) (Dec 28, 2026). The post has no skill files. This project isn't affiliated with or endorsed by its author.
- **Some of the structure** follows [elemental-agent-skills](https://github.com/frankchu91/elemental-agent-skills) by Haobing Chu (MIT): the two project files, the research folder, the limit that must hold while a goal is met, the rule that a principle has to reject something, saying before a test what would count, testing cheaply before building, and the four verdicts. See [NOTICE](NOTICE).
- The skill texts and examples were written for this project, with help from AI assistants.

## License

[MIT](LICENSE)
