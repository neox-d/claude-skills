# claude-skill-scientific-rephrase

A [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) that rephrases natural-language input into precise language a downstream agent (another AI, a collaborator, or your future self) can act on without guessing.

## What it does

When you invoke it, the skill rewrites a vague description by:

- naming **operations** specifically (`extend` → `extrapolate along the tangent`, `match` → `reflect across the vertical axis`)
- naming **entities and relations** as specifically as the source allows
- borrowing vocabulary from geometry, logic, statistics, kinematics, etc. — only where it pins down what a vague word was gesturing at

The output is still prose. No equations, no LaTeX, no pseudocode.

## Why

A common failure mode when prompting an AI — especially for visual, code, or design tasks — is using gesture-words ("smooth that out", "make it flow") instead of operation-words ("fit a Bézier curve through these points", "advect along this path"). The downstream agent then guesses, often badly. This skill closes that gap, without requiring expertise in the source domain — beginner-level vocabulary is usually enough.

## Example

**Input:** "Take the curve at the top and extend it down so it kind of wraps around and meets the other side."

**Rephrased:** "Extrapolate the upper curve along its tangent, continuing it as a smooth arc until it terminates at the corresponding point on the opposite edge."

## Triggering

The skill only fires on explicit invocation, e.g.:

- "rephrase this scientifically"
- "make this description precise"
- "use the scientific-rephrase skill on …"
- "I'm about to prompt another AI with this — tighten it up"

It will not fire on generic "explain this" or "summarize this" requests.

## Install

Clone this repo into your Claude Code skills directory, or install it from the [neox-d marketplace](https://github.com/neox-d/claude-plugins).

## Layout

```
scientific-rephrase/
└── SKILL.md
```

## License

MIT
