---
name: scientific-rephrase
description: Rephrase a natural-language description into precise language that a downstream agent (another AI, a collaborator, the user's future self) can act on without guessing. Use only when the user explicitly invokes this skill (e.g. "rephrase this scientifically", "use the scientific-rephrase skill", "make this description precise"). The goal is to name operations and structure exactly — borrowing vocabulary from geometry, logic, set theory, kinematics, statistics, or other sciences when (and only when) those concepts pin down what a vague word was gesturing at. Do NOT trigger on general "explain" or "summarize" requests.
---

# Scientific Rephrase

Translate a vague natural-language description into one precise enough to act on. The output is still prose — not equations, not LaTeX, not pseudocode — but it names operations, entities, and relations specifically enough that a downstream agent can execute on it without filling in gaps by guessing.

## When to use

Only when the user explicitly invokes this skill. Common invocations:
- "rephrase this scientifically"
- "make this description precise"
- "use the scientific-rephrase skill on …"
- "I'm about to prompt another AI with this — tighten it up"

Do not trigger on generic "explain this" or "summarize this".

## Why this matters

A common failure mode when prompting a downstream agent — especially an AI generating visuals, code, or designs — is that the prompt uses gesture-words ("extend it", "make it flow", "smooth that out") instead of operation-words ("extrapolate the curve", "mirror across the vertical axis", "apply a Bézier fit"). The downstream agent then guesses, often badly. This skill closes that gap.

The user often does not need to be an expert in the relevant field. Beginner-level vocabulary from geometry, set theory, logic, or kinematics is usually enough — the win comes from *naming the operation*, not from sophistication.

## Core principle

Precision, not jargon. Every substitution of a casual word for a technical one should reduce ambiguity or expose structure that was hidden in the original phrasing. If a technical term would obscure rather than clarify, leave the plain word alone.

## How to rephrase

Work through the input in this order:

1. **Identify the entities.** What are the nouns referring to — objects, shapes, agents, processes, states, populations, events? Name each one as specifically as the source allows.

2. **Identify the operations.** This is the highest-leverage step. Vague verbs — "extend", "match", "smooth", "flow", "balance", "tighten", "open up" — are almost always standing in for a named operation. Replace them with the specific one:
   - *extend* → extrapolate, continue tangentially, mirror, tile
   - *match* → align, register, reflect, scale to
   - *smooth* → interpolate, fillet, fit a curve through, low-pass filter
   - *flow* → follow a path, advect along, curve continuously
   - *balance* → equalize, center, distribute symmetrically about an axis

3. **Identify the relations.** What connects the entities — causation, correlation, transformation, containment, ordering, equivalence, adjacency, symmetry? Replace vague connectives ("affects", "goes with", "leads to") with the most specific relation supported by the source.

4. **Identify quantifiers and modifiers.** "Some", "a lot", "usually", "quickly" — each is a candidate for a more precise framing (frequency, magnitude, rate, probability, proportion). Do not invent numbers; if the source is vague, name the *type* of quantity instead (e.g. "a non-trivial proportion" rather than "70%").

5. **Borrow concepts only where they earn their place.** Reach for vocabulary — monotonic, asymptotic, equilibrium, threshold, feedback loop, marginal, conditional, necessary vs. sufficient, signal vs. noise, tangent, vertex, locus, orthogonal — when the underlying structure genuinely matches. Do not force a metaphor.

6. **Preserve the original claim.** Rephrasing must not strengthen, weaken, or extend it. If the source says "tends to", keep the hedge.

## Output format

Return the rephrased version as plain prose. Mirror the source's paragraph structure. No headers, commentary, or preamble unless the user asks. If a borrowed concept deserves a brief gloss, put it inline in parentheses rather than as a footnote.

## Examples

**Input (design prompt):** "Take the curve at the top and extend it down so it kind of wraps around and meets the other side."

**Rephrased:** "Extrapolate the upper curve along its tangent, continuing it as a smooth arc until it terminates at the corresponding point on the opposite edge."

---

**Input (design prompt):** "Make the two halves match but flipped."

**Rephrased:** "Reflect the right half across the vertical axis so it is congruent with the left half."

---

**Input (description of a process):** "When it rains a lot, the river usually floods, and that messes up the crops downstream."

**Rephrased:** "Sustained high rainfall is generally followed by the river exceeding its banks, which in turn disrupts agricultural output in the downstream catchment."

---

**Input (description of a trend):** "The more you practice, the better you get, but after a while it stops making much of a difference."

**Rephrased:** "Performance increases monotonically with practice volume, but the marginal gain per additional unit of practice diminishes, approaching an asymptote."

## What to avoid

- **Empty jargon.** Don't substitute a long technical word for a short plain one if the meaning is identical.
- **Spurious precision.** Don't introduce numbers, units, or formal definitions absent from the source.
- **Forced mathematization.** A description of a friendship is not improved by "dyadic affiliative bond" unless the surrounding analysis genuinely calls for it.
- **Loss of hedging.** "Often", "tends to", "in many cases" carry information; preserve them as "frequently", "is generally observed to", "in a substantial subset of cases" — not as bare assertions.
- **Guessing the operation.** If the source verb is genuinely ambiguous (e.g. "make it pop" could mean increase contrast, add a highlight, or enlarge), say so and offer the most likely candidates rather than picking one silently.
