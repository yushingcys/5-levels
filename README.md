# 5 Levels

An [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) for Claude that explains any topic five times, each level deeper than the last. Inspired by WIRED's *5 Levels* video series, where one expert explains a concept to five people of increasing expertise.

| Level | Reader |
|---|---|
| 1 | Child |
| 2 | Teen |
| 3 | College student |
| 4 | Grad student |
| 5 | Expert in the topic's own field, e.g. a senior physician for medicine or a research mathematician for math |

## Why

AI now writes more than we can easily understand, and human verification has become the bottleneck. This skill is built to help you actually understand something, not just read about it:

- **One running example** is carried through all five levels, so you watch the same idea deepen instead of reading five unrelated explanations.
- **Each level starts from what that reader already knows**, as the WIRED experts do.
- **A check question ends every level**, with an answer key at the end, so you can tell whether you really understood before moving up.
- **Level 5 is two experts talking shop**: daily practice (tools, judgement calls, how things fail) and the frontier (what's unsolved, where people disagree).

If the conversation already contains an expert-level explanation of the topic, Level 5 is skipped instead of repeated.

## Install

### Claude Code

Copy the skill folder into your personal skills directory:

```bash
git clone https://github.com/yushingcys/5-levels.git
cp -R 5-levels/5-levels ~/.claude/skills/
```

Or, to use it in a single project only, copy it to `.claude/skills/` inside that project.

### Claude.ai / Claude desktop app

Zip the `5-levels` folder (the one containing `SKILL.md`) and upload it under **Settings → Capabilities → Skills**.

## Use

- `/5-levels the Riemann hypothesis`
- "Explain how TCP congestion control works in five levels."
- `/5-levels` with no topic explains the most recent thing discussed in the conversation, such as a solution just proposed or a bug just diagnosed.

## Tip: pair it with a `human/` folder

In a project or repo, keep a `human/` folder that holds everything *you* need to read: specs, design decisions, summaries of what the AI built, anything you're responsible for verifying. The rest of the repo can be written for agents; `human/` is your reading list.

Then run 5-levels on it, for example `/5-levels human/auth-design.md`, and climb until you can answer the check question at your level. Save the explanations back into `human/` so they're there the next time you, or a teammate, need them.

## Credit

The five-reader format comes from WIRED's *5 Levels* series. This project is not affiliated with or endorsed by WIRED.

## License

[MIT](LICENSE)
