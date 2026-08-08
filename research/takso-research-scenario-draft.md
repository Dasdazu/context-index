# Research Scenario (Draft 4): Takso as a Structured Knowledge Base for Understanding Human Values

*Internal discussion document — for sharpening the research question with colleagues, not a finalised proposal.*

Last updated: 2026-08-09

---

## 1. The overarching problem

Public policy and commercial initiatives find it comparatively easy to measure
**inputs** (resources committed) and **outputs** (products or activities
delivered) — a basic return-on-investment view of "something happened." What
those metrics do not show is whether anything actually changed for the person
or community the activity was for. That missing knowledge — the **outcome**
for the participant or intended beneficiary, and the **impact** that outcome
represents at a broader scale — is far harder to capture, because it requires
understanding something qualitative and value-laden, not just countable.

Takso exists to close that gap: it records the whole narrative of an activity
as it happens, structured against a schema of 22 measurable outcomes across
five public policy domains, so that outcome and impact become as trackable as
input and output have always been. This research scenario is about testing
whether that same structural approach — applied at growing scale — also gives
Takso an edge over a general LLM in understanding the human values underlying
those outcomes.

## 2. Background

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
just to record what happened, addressing the inputs/outputs-vs-outcomes/impact
gap described in Section 1.

As more activities are recorded, two things grow in parallel:
- A larger corpus of narrative data.
- A more complete indexed/metadata representation of human activity, structured
  consistently against that same underlying schema.

## 3. The shift since public LLMs

Since LLMs became publicly available, there has been rapid proliferation of
differently-weighted models. Some draw purely on general published
language/knowledge; others (e.g. RAG systems) draw on bespoke, curated data
sources.

A general LLM's answers are shaped by whatever digital data happens to be
available to it — a mix that is broad but uncontrolled, inconsistent in
provenance, and not structured around any single coherent model of human
behaviour or values.

## 4. Research question

> As Takso grows its complex but consistent human-knowledge corpus (as indexed
> data and metadata), how much more accurate is it at understanding human values
> when answering questions, compared with a general LLM operating on its own?

## 5. Human values framework (working)

Takso's five top-level outcome domains (Cultural, Social, Economic,
Environmental, Governance) act as a public policy grouping mechanism — the
success or failure of a policy in a domain is understood by how well it
matched the values of the community of interest the policy was aimed at. This
is the same domain structure that gives Takso its answer to the Section 1
measurement problem: outcomes and impact become legible against these domains
in a way inputs/outputs alone cannot show.

Underneath that grouping, values themselves sit on **positive–negative
continua**, with each continuum spanning related aspects rather than being a
single term. Working examples:

- Participation, engagement and democracy
- Tolerance, compassion and inclusion
- Freedom, justice and equality
- Peace, safety and security
- Health, wellbeing and vitality
- Creativity, imagination and innovation
- Love and respect for the environment

These values manifest through several layers:
- **Identities, knowledge, beliefs, values, attitudes and understanding**
- **Way of life** — customs, codes and manners, dress, cuisine, language, arts,
  technology, religion and rituals
- **Norms and regulations of behaviour** — traditions and institutions

This framework matters methodologically because it gives the research a way to
decompose "accuracy in understanding human values" into testable components,
rather than treating it as one undifferentiated construct. A candidate
approach: test accuracy per continuum, and/or per manifestation layer, rather
than only at the level of the five top-level domains.

## 6. Open methodological questions — for the group

**6.1 Establishing testability is itself a core research task.**
Before comparative accuracy can be measured, the group needs to define what
"accurate understanding of human values" would look like operationally — this
is not a preliminary detail but one of the central pieces of work the research
needs to produce. Candidate directions to discuss:
- Expert panel scoring of responses against the values framework in Section 5.
- Comparison against documented outcomes already recorded in Takso.
- Existing values-measurement literature (e.g. Schwartz values theory) as a
  cross-check or scaffold for the framework above.

**6.2 Comparison scope.**
The comparison is Takso vs general LLM — not a contest between different
classes of general LLM. "General LLM" here is treated as a single category
that includes any model tested, whether frontier (leading proprietary/
closed-weight) or open-weight. No specific models are nominated at this
stage; selection happens once the study design and question set are settled,
and can draw from either category on equal footing — keeping the framing
durable as the model landscape shifts.

**6.3 Unit of comparison.**
Same question posed to Takso (with its corpus) vs the same question posed to a
general LLM with no Takso data — controlling for prompt, framing, and context
window. Needs a representative question set, likely drawn from real Takso use
cases and mapped against the values framework in Section 5.

**6.4 Scoping of "human values" in the test.**
Does Takso answer more accurately within its own outcome domains specifically,
or is the claim broader — general human values understanding, not limited to
the domains it was designed to track? The framework in Section 5 gives a
structure for testing both readings.

**6.5 Data and licensing.**
Takso data for this research can be used as **anonymised data** — it is the
structure and connected metadata, not the identifying content, that carries
the research value. The existing licence permits anonymised aggregation and
analysis, which resolves most of the consent/privacy exposure for using real
activity narrative data in the study.

## 7. Suggested next step

Circulate this draft to the group as-is, gather reactions to the open questions
in Section 6 (with Section 5's values framework as a shared reference point),
then converge on a scoped pilot design once there's rough agreement on
evaluation method and question-set design.
