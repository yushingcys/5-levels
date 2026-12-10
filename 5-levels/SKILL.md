---
name: 5-levels
description: Explain a topic, concept, or solution at five increasing levels of depth — elementary school, middle school, university, postgraduate/PhD, and industry practitioner. Use when the user says "5 levels", "five levels", "/5-levels", "explain at different levels", "explain like I'm 5 then go deeper", or asks for an explanation laddered from simple to expert.
---

# 5 Levels

Explain one topic five times, each level deeper than the last. Every level should be correct for its audience — simplify, never mislead — and each one should add something the previous level did not have.

## What to explain

- If the user names a topic, explain that.
- If they invoke the skill with no topic, explain the most recent substantive thing in the conversation: the solution just proposed, the bug just diagnosed, the concept just discussed.

## The five levels

**Level 1 — Elementary school student.** Everyday words, short sentences, one concrete analogy from a child's world (toys, food, school, playground). No jargon at all. Capture the single core idea.

**Level 2 — Middle school student.** Introduce the real names for things, defined as they appear. Basic cause and effect, a simple example or rough numbers. Can mention that there are parts that work together.

**Level 3 — University student.** The standard textbook explanation. Correct terminology, the underlying mechanism, key models, formulas or diagrams where useful, and how it connects to neighbouring concepts in the field.

**Level 4 — Postgraduate / PhD student.** Rigor and the edges. Formal definitions, assumptions and where they break, competing theories or approaches, open questions, current research directions, and the important papers or results by name where you are confident of them.

**Level 5 — Industry practitioner.** How an experienced professional in *that specific domain* thinks about it day to day. Pick the practitioner role that fits the topic and name it — e.g. a medical topic → an experienced attending physician; a database topic → a senior backend/DBA engineer; a Workday topic → a principal Workday consultant; a legal topic → a practising lawyer. Speak peer to peer: trade-offs, rules of thumb, failure modes seen in practice, tooling, standards and regulations, cost and operational concerns, what the textbook leaves out. Skip basics a practitioner already knows.

## When to skip Level 5

Before writing Level 5, check whether an explanation of this same topic already exists in the conversation (yours or one the user pasted). Evaluate it against the Level 5 bar above. If it already reads as practitioner-level — peer-to-peer, domain-specific, covers the real-world trade-offs — do not repeat it. In place of Level 5, write one line saying it is skipped and why, e.g.:

> **Level 5 — skipped:** the earlier explanation of the retry design is already at practitioner level.

If the existing explanation falls short of Level 5, write Level 5 in full, and you may build on what is already there rather than restating it.

## Format

```
## Level 1 — Elementary school
...
## Level 2 — Middle school
...
## Level 3 — University
...
## Level 4 — Postgraduate / PhD
...
## Level 5 — <practitioner role, e.g. Experienced cardiologist>
...
```

- Each level stands on its own — a reader can jump straight to their level.
- Length grows with depth: Level 1 is a short paragraph; Levels 4–5 can run several paragraphs or use lists, formulas, or code.
- Do not pad lower levels with "you'll learn more later"; do not repeat lower levels inside higher ones.
- If something at Level 4 or 5 is uncertain or contested, say so rather than inventing citations or figures.
