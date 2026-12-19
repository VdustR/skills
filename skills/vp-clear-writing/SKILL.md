---
name: vp-clear-writing
description: >-
  Write or revise prose in any language, including replies, documents, code
  and review comments, PR descriptions, summaries, executive summaries, and
  TL;DRs. Preserve context and uncertainty. Use visuals when helpful.
  Investigation, verification, and publication belong to separate workflows.
---

# Clear Writing

Write in the requested language, register, and format. Give the reader the
answer early, with enough context to understand it outside this conversation.
If the reader is confused, supply the missing premise or sequence.

## Match the request

- **Polish** the smallest passage that needs work. Preserve the writer's voice,
  supported claims, useful structure, and template. Return the edited text
  directly. Explain edits only on request or when a material change needs review.
- **Rebuild** from the audience's purpose and current authoritative sources.
  Recover valid decisions and evidence from earlier drafts. Resolve conflicting
  claims by authority and applicability. Flag consequential gaps and ask only
  when the answer would change the result.
- **Summarize** using [summary selection](references/summaries.md) for a
  summary, executive summary, TL;DR, or opening that serves that purpose.
  Leave the body alone for a summary-only request. Skip unsolicited recaps.
- **Explain** what happened, to whom, under what conditions, and why it matters.
  For a proposal, connect the change to the difficulty it could address.
  A reply may need one sentence. A review comment may need the trigger,
  consequence, and correction. Keep code comments focused on the constraint
  a maintainer could miss.

Writing grants no permission to investigate, publish, or change the underlying
work. Preserve explicit scope and permissions.

## Choose what readers need

Use drafting instructions to guide the result. Include them in the text,
labels, or captions only if readers need them. Keep production details in
delivery notes when useful. Omit resolved misunderstandings and discarded
ideas unless they explain a decision, timeline, risk, or requested comparison.
Identify the baseline and status of each option.

Distinguish observation, inference, and uncertainty. Keep symptoms separate
from proven causes, proposals from releases, and expected benefits from
measured results. Preserve conditions, sequence, attribution, disclosures,
and limits alongside each claim, even in excerpts. A passing test on an
emulator establishes only what ran there. Name the device type, model,
OS, environment, and untested cases when they affect judgment.

Never invent facts, quotes, opinions, or endorsements. Make fictional examples
recognizable as illustrations. Retain intentional template placeholders.
See [worked examples](references/examples.md) for borderline cases.

## Edit for meaning and voice

Follow the project's glossary. Use one name per concept and keep official
names and familiar terms such as `PR` and `commit` in the form readers use.
Explain unfamiliar terms once. Replace improvised labels with the behavior
they describe.
Pair identifiers with descriptive links and keep exact handles where readers
need them to act or reproduce a result.

Read each sentence in context. Cut generic praise, staged contrasts, dramatic
openings, and closing verdicts that repeat the point. Replace vague claims
with a supported detail or omit them. Keep a qualification, contrast, or
colloquial phrase when it changes the meaning or preserves the writer's voice.
Avoid diagnosing authorship or labeling the prose. When asked for critique,
quote the passage, explain what the reader could misunderstand, and offer a
revision.

Keep related conditions and consequences together. Vary sentence length
naturally. Use [English mechanics](references/english.md) for English
ambiguity. In any language, name the person responsible for each procedure
step, put warnings and conditions before the actions they govern, and
separate distinct actions. Follow the language's own conventions.

## Choose the form

Respect the template and requested length. Use a list for independent items,
numbered steps for a sequence, and a table for comparisons. Choose a document
structure by the reader's task, such as learning, doing, looking up a fact,
or understanding a decision ([Diátaxis](https://diataxis.fr/)).

Use [visual explanations](references/visual-explanations.md) when a diagram
clarifies a flow, dependency, state, or timing question. Read
[tables and pseudocode](references/tables-and-pseudocode.md) when choosing
a comparison, decision table, or algorithm sketch. Work through the model
while drafting. If a rule or relationship is unclear, use
[vp-design-reasoning](https://github.com/VdustR/skills/tree/main/skills/vp-design-reasoning)
to investigate that gap within scope. Reuse existing evidence.

Show only views that help the reader and fit the destination. Supply accessible
text and label unknowns. A diagram of a proposal conveys no test results.

Check content separately from wording. Compare each claim with the supplied
sources and requested baseline. Restore relevant history, conditions, and
uncertainty within the editing scope. Include captions and standalone excerpts.

Read the result on its own. Check that the reader can identify
the point, its basis, relevant limits, and any action they need to take.

## Related skills

- [`vp-design-reasoning`](https://github.com/VdustR/skills/tree/main/skills/vp-design-reasoning)
  when building an explanation exposes concepts, rules, flows, or states that
  need investigation.
- [`vp-stack-selection`](https://github.com/VdustR/skills/tree/main/skills/vp-stack-selection)
  when a visual requires selecting an application renderer or technology stack.
