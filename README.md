# 5 Levels

An [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) for Claude that explains any topic five times, each level deeper than the last:

| Level | Audience | What it adds |
|---|---|---|
| 1 | Elementary school student | The single core idea, in everyday words with one kid-friendly analogy |
| 2 | Middle school student | Real terminology, cause and effect, a simple example |
| 3 | University student | The textbook mechanism, formulas, links to neighbouring concepts |
| 4 | Postgraduate / PhD student | Formal definitions, where assumptions break, open questions, key papers |
| 5 | Industry practitioner | Peer-to-peer: trade-offs, rules of thumb, real-world failure modes |

Level 5 adapts to the field. A medical question is answered as if you were an experienced physician, a database question as if you were a senior DBA, a math question as if you were a research mathematician.

If the conversation already contains a practitioner-level explanation of the topic, Level 5 is skipped instead of repeated.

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

## License

[MIT](LICENSE)
