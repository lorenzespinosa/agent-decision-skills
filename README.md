# Agent decision skills

Three short skills that let an AI agent make more choices on its own, and tell it when it still has to ask.

| Skill | Question it answers | File it uses in your project |
|---|---|---|
| [design-principles](skills/design-principles/SKILL.md) | Which option would the owner pick? | `PRINCIPLES.md` |
| [project-goals](skills/project-goals/SKILL.md) | What do "done" and "working" mean, in numbers? | `GOALS.md` |
| [empirical-research](skills/empirical-research/SKILL.md) | Is this idea worth building? | `docs/research/` |

You approve the principles and goals. Until you do, the agent may use them as advice only.

## What these skills insist on

- **An ask-first list.** No principle can approve going live, spending money, permanent deletes, or anything that reaches other people.
- **A rule for blockers.** Reviews stop after an agreed number of rounds, and invented problems don't start another one.
- **One verdict.** Research ends in adopt, adapt, reject or ask.

This is written guidance. It doesn't technically stop an agent, so keep your agent's own permission settings on.

## Status

Early version. No benefit has been measured yet. A test that compares an agent's choices with an owner's past choices, with and without the files, is planned. Results will be added here, good or bad.

## Install

The skills are plain Markdown. There are no scripts, and nothing connects to the internet. Read them first, then copy the three folders:

```sh
# Claude Code
mkdir -p ~/.claude/skills
cp -Rn skills/* ~/.claude/skills/

# Hermes Agent
mkdir -p ~/.hermes/skills/decide
cp -Rn skills/* ~/.hermes/skills/decide/
```

`-n` keeps any file that is already there.

## Start

1. Ask your agent: "Use design-principles to draft PRINCIPLES.md from decisions I already made here."
2. Ask: "Use project-goals to draft GOALS.md. Measure what you can, and write 'not measured' for the rest."
3. Correct both files, then change their status line to `Status: approved <date>`.
4. When a new idea comes up, ask: "Use empirical-research on this before building it."

[examples/](examples/) has a filled-in set for an invented plant shop.

## Credits

- **The idea** of these three skills, and their names, come from [Lauren Tan's post on X](https://x.com/poteto/status/2137630422595231887) (Dec 28, 2026). The post has no skill files. This project isn't affiliated with or endorsed by its author.
- **Some of the structure** follows [elemental-agent-skills](https://github.com/frankchu91/elemental-agent-skills) by Haobing Chu (MIT): the two project files, the research folder, testing cheaply before building, and the four verdicts. See [NOTICE](NOTICE).
- The skill texts and examples were written for this project, with help from an AI assistant.

## License

[MIT](LICENSE)
