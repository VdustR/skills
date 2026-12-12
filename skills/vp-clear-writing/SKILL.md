---
name: vp-clear-writing
description: >-
  Write or revise prose in any language, including replies, documents, code
  and review comments, PR descriptions, summaries, executive summaries, and
  TL;DRs. Preserve context and uncertainty. Use visuals when helpful.
  Investigation, verification, and publication belong to separate workflows.
---

# Clear Writing

Preserve the requested scope, language, format, template, and permissions.
Choose the shortest wording that keeps the meaning clear.

## Establish the reader's need

Identify the audience, purpose, and format. Ask only about gaps that would
materially change the result. For polishing, make the smallest edit that
preserves supported claims, useful structure, purpose, and voice. For a
rebuild, organize around reader needs and current authoritative sources.
Recover still-valid facts, evidence, and decisions from earlier drafts.
Replace superseded conclusions and flag consequential conflicts. Recency
alone does not establish authority.

Write for someone outside the session. Give the answer, finding, decision,
or action early, supplying any premise the reader needs first. If a reader
is confused, find the missing context. Pair identifiers and links with
descriptive names. Replace local aliases and unexplained numbers with their
meaning. Keep exact handles in evidence or reproduction notes when needed.
Retain details that affect judgment, such as physical device versus emulator,
model, OS, environment, tested behavior, and limits.

## Choose what belongs before rewriting

Keep what helps the reader understand, decide, act, or experience the work.
Omit drafting history, withdrawn suggestions, and resolved misunderstandings
unless requested or needed to explain causes, options, tradeoffs, evidence,
risk, or action. A decision record may need rejected options and an incident
report may need a timeline. For comparisons, identify the requested baseline
and each side's status. Distinguish drafts, proposals, approved changes,
and released behavior. Ask if a missing baseline changes the comparison.

Let authoring instructions shape the work, including labels and captions.
Include an instruction as content only when the audience needs it, as in
an editor's checklist. Put production details in delivery notes only when
useful to the recipient. Keep material limitations, attribution, and necessary
disclosures with the claims they qualify, even in standalone excerpts.

Never invent facts or attribute unsupported opinions to real people. In
authorized fiction and examples, use plausible details and enough context
to distinguish illustration from real identities, events, endorsements,
or evidence. Avoid repeating labels when context suffices. Keep deliberate
template placeholders for values readers must supply. See
[context and wording examples](references/examples.md) for paired cases.

## Build an explanation the reader can follow

For a problem or proposal, show who encounters what difficulty, when, and
with what consequence. Connect the response to the specific improvement it
enables. Distinguish symptoms from proven causes, proposals from implemented
changes, and expected benefits from observed results. Preserve gaps or ask
when essential. Avoid unsupported promises and generic claims of value.

Introduce concepts before using them. Give each paragraph one point and
connect it to the next through cause, consequence, response, tradeoff, or
evidence. Keep implementation details near the behavior they explain.
Move distracting detail later. Use concrete examples to clarify triggers,
behavior, or benefits. Fit the reasoning to the form. A short reply may
need only a result and reason, while a proposal may need the full argument.

## Explain visually when useful

Proactively add a diagram when relationships, flows, states, timing, or branching
choices become easier to understand visually; do not wait for the reader to ask.
Choose the representation for the question, then a tool the destination supports.
Use the [visual explanation guide](references/visual-explanations.md) for user
flows, workflows, state diagrams, decision trees, architecture, and data views.
Keep the explanation, evidence limits, and accessible text alongside the visual.
Preserve explicit format constraints and focused edits; a single fact or simple
sentence does not need a decorative diagram. A diagram must not invent missing
behavior or imply that a proposed system has been tested.

Tables, diagrams, and pseudocode can also help form an explanation before its
conclusion is settled. If constructing one exposes an unresolved concept, rule,
handoff, or state transition, use
[vp-design-reasoning](https://github.com/VdustR/skills/tree/main/skills/vp-design-reasoning)
to investigate that part of the model. Reuse the working representation and
evidence; do not invent a missing relationship for a smoother explanation or
restart completed analysis. Choose which views belong in the final text by the
reader's need and requested format.

## Preserve meaning and evidence

- Keep conditions, causes, sequence, limitations, and uncertainty that affect
  interpretation or action. Name the actor or referent when it would be unclear.
- State observed facts directly. Distinguish supplied claims, inference, and
  unknowns when the distinction matters; preserve useful source references.
- Prefer concrete behavior and consequences to broad labels or praise. Use only
  details supported by the source. A precise qualitative statement is better
  than an invented number.
- Split sentences with competing points. Keep the logical connection explicit;
  do not turn complete explanations into clipped status fragments.

## Use the language and terms readers recognize

Write naturally in the requested language, including its grammar and punctuation.
Do not impose English word counts, syntax, or a controlled vocabulary on other
languages.

Use standard terminology customary in the subject area and for the intended
audience. Keep one term per concept; do not cycle through synonyms or invent
names for ordinary concepts. Preserve identifiers and official names. When the
repository keeps a glossary, use its terms before coining new ones.

Do not force translations of terms commonly used in their original language, or
introduce uncommon literal translations. In software development, keep terms
such as `pull request`, `PR`, and `commit` in English where that is the audience's
customary usage. Use established translations where those are customary. When
readers need help, explain the concept briefly without replacing its name or
automatically pairing every term with a translation.

## Remove wording that adds no information

Remove ceremonial openings and closings, repeated conclusions, vague attribution,
unsupported intensifiers, invented importance, and dramatic setups. Prefer direct
verbs and concrete referents when they make the sentence clearer.

Judge the function of a phrase rather than maintaining a banned-word list. A
contrast, hedge, transition, summary, or emphasis can stay when it conveys a real
distinction, uncertainty, relationship, or navigation cue. Delete it when it only
adds drama or repeats what the text already establishes. Do not infer AI
authorship from these patterns.

## Fit the form to the job

Use paragraphs for connected explanations, bullets for parallel information,
numbered steps for ordered actions, and tables for comparisons. Add headings
when they help readers navigate. Avoid fixed sentence lengths, list limits, and
mandatory sections or next actions.

Choose tables for comparable attributes, mappings, or rule coverage; choose
pseudocode when ordered conditions, iteration, or data transformations need
precision without a language-specific implementation. Read
[tables and pseudocode](references/tables-and-pseudocode.md) when choosing these
forms, including decision/transition tables and runnable-code boundaries. Do not
force sequential human instructions into a table or disguise pseudocode as a
tested implementation.

Let the context determine what the reader needs:

- A reply gives the answer and relevant state; add a next action only if needed.
- A document supplies the purpose, context, conditions, and detail needed to use it.
  When writing or restructuring a document, decide which need it serves: a
  tutorial teaches by doing, a how-to gives steps to a goal, a reference
  states facts for lookup, and an explanation gives context and reasons.
  Prefer one need per document and link to another document for the rest. A
  how-to that stops to explain, or a reference that argues, makes the document
  harder for each of those readers to use. This follows
  [Diátaxis](https://diataxis.fr/).
- A code comment explains a non-obvious reason, constraint, or tradeoff rather
  than narrating the code.
- A review comment identifies the problem, trigger, consequence, and proposed
  correction without claiming an unverified cause as fact.
- A pull request description explains the problem, resulting behavior, and
  relevant verification or limitations for a reader without the conversation.

When writing or rewriting a summary, TL;DR, executive summary, or an opening
whose purpose is to summarize a larger source, read and apply
[summary selection](references/summaries.md). Apply it only to the summary
portion; a summary-only request does not authorize rewriting the body. Do not
add a summary to every artifact or load summary guidance for ordinary prose
edits that do not need one. Read [references/examples.md](references/examples.md)
when an example would help resolve a wording or context decision. Read
[references/english.md](references/english.md) for procedure wording, patterns
that add nothing, and, for an English artifact, ambiguity checks.

## Check the result

Read without the conversation or local setup. Can the reader identify the
main point, its basis, any action, and the limits? For a proposal, check the
problem, consequences, response, and supported or expected value.

Check content separately from wording. Verify each point against the sources
and baseline. Restore missing history, conditions, or uncertainty. Check
labels, captions, asides, and standalone excerpts for necessary context and
unnecessary process notes. Confirm clear referents, customary terms, format,
and editing scope. Explain edits only on request or when it helps the reader
assess a material change.

## Related skills

- [`vp-design-reasoning`](https://github.com/VdustR/skills/tree/main/skills/vp-design-reasoning)
  when building an explanation exposes concepts, rules, flows, or states that
  need investigation.
- [`vp-stack-selection`](https://github.com/VdustR/skills/tree/main/skills/vp-stack-selection)
  when a visual requires selecting an application renderer or technology stack.
