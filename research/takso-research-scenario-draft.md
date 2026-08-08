# Research Scenario (Draft 1): Takso as a Structured Knowledge Base for Understanding Human Values

*Internal discussion document — for sharpening the research question with colleagues, not a finalised proposal.*

Last updated: 2026-08-09

---

## 1. Background

Takso was designed in 2015 as an outcomes-planning platform. From the outset, its
activity narrative data was built for machine reading, not human reading — the
underlying premise being that no aggregated bank of narrative data would ever be
practical for a person to read end-to-end, but it could still be usefully
structured for a machine.

The structure of that narrative is not arbitrary. It draws on patterns in how
humans understand and describe action and outcome — patterns with roots in
evolutionary psychology, consistent across long timescales of human behaviour.
This structural choice is what has allowed Takso to shape *how* planning,
outcomes understanding, reporting, and organisational consulting happen — not
just to record what happened.

As more activities are recorded, two things grow in parallel:
- A larger corpus of narrative data.
- A more complete indexed/metadata representation of human activity, structured
  consistently against that same underlying schema.

## 2. The shift since public LLMs

Since LLMs became publicly available, there has been rapid proliferation of
differently-weighted models. Some draw purely on general published
language/knowledge; others (e.g. RAG systems) draw on bespoke, curated data
sources.

A general LLM's answers are shaped by whatever digital data happens to be
available to it — a mix that is broad but uncontrolled, inconsistent in
provenance, and not structured around any single coherent model of human
behaviour or values.

## 3. Research question

> As Takso grows its complex but consistent human-knowledge corpus (as indexed
> data and metadata), how much more accurate is it at understanding human values
> when answering questions, compared with a general LLM operating on its own?

## 4. Why this matters (working rationale)

- If Takso's structural grounding in evolutionary/behavioural patterns gives it
  a genuine advantage in value-accuracy over general LLMs, this is a testable,
  differentiating claim for Takso — not just a data-volume argument, but a
  data-*structure* argument.
- It would also bear on how Takso should evolve: is the advantage coming from
  volume of narrative data, from the consistency/coherence of the schema, or
  from the combination of both?

## 5. Open methodological questions — for the group

This is the part most needing colleague input before the question can be
operationalised into a study design.

**5.1 What does "accuracy in understanding human values" mean, in a testable sense?**
Options to consider and discuss:
- **Expert panel scoring** — human judges (which expertise? cultural policy,
  psychology, ethics?) rate responses from Takso vs a general LLM against a
  rubric.
- **Comparison against documented outcomes** — where Takso already holds
  recorded, real-world outcome data, test whether its answers align with what
  actually happened/was valued in that recorded activity.
- **Other approaches** — e.g. inter-rater reliability studies, value-alignment
  frameworks from existing literature (Schwartz values theory, etc.), or a
  hybrid.

**5.2 What counts as a "general LLM" comparison?**
- Named specific models (GPT, Claude, Gemini, etc.), acknowledging each has its
  own training data and behaviour, or
- A generic framing that doesn't tie the claim to any one vendor's current model
  (more durable, but less concrete to test).
- This affects reproducibility and how the claim ages as models change.

**5.3 What's the unit of comparison?**
- Same question posed to Takso (with its corpus) vs the same question posed to
  a general LLM with no Takso data — controlling for prompt, framing, and
  context window.
- Need to define a representative question set — likely values-laden planning
  or outcome-interpretation questions drawn from real Takso use cases.

**5.4 What's "human values" scoped to, here?**
- Takso's own outcome domains (Cultural, Social, Economic, Environmental,
  Governance) give one possible scoping — i.e. does Takso answer more
  accurately *within its own domain* of outcomes, or is the claim broader
  (general human values, not just outcomes it was designed to track)?

**5.5 Data and ethics considerations (flagging early)**
- Using real organisational/activity narrative data raises consent and privacy
  questions — need to check what's usable for a study vs what would need
  de-identification or synthetic equivalents.

## 6. Suggested next step

Circulate this draft to the group as-is, gather reactions to the open questions
in Section 5 rather than trying to answer them solo, then converge on a scoped
pilot design once there's rough agreement on evaluation method and comparison
scope.
