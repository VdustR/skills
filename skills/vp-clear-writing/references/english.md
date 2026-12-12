# English Mechanics and Prose Checks

Use these checks when English wording leaves the actor, scope, or sequence unclear.

## Leave no English sentence open to two readings

- Keep "only", "not", and "also" next to the word they change. "Only fails on
  growth" and "fails only on growth" say different things.
- Make every "it", "they", "this", and "which" point at one noun. Repeat the
  noun when in doubt. Do not use "this" or "which" to point at a whole clause.
- Break up a long noun string. "The proto import budget check script" becomes
  "the script that checks the proto-import budget".
- Keep the articles and small structural words. "Remove backup file" reads
  two ways; "Remove the backup file" reads one. Keep "that" in "Ensure that
  the switch is off". Repeat the article in a series when the items are
  separate things: "the client and the host".
- Say which parts "and" or "or" joins when a sentence can group two ways.
  "Both... and", "either... or", and "if... then" are free disambiguators.
- Give each word one meaning and one job in the document. If "check" means
  inspect, do not also use it for restrain. Call each thing by one name.
- Do not drop a verb from the second half of a parallel sentence. "Phase 1
  moves the converters and Phase 2 the runtime" leaves Phase 2 without one.
- Prefer periods to semicolons. Replace a dash used as a connector with a new
  sentence. Make text in parentheses a full grammatical unit or its own
  sentence. Write "a, b, or both" instead of "a/b".
- Delete a trailing "-ing" clause that pretends to explain meaning, such as
  "highlighting the team's commitment", or replace it with the concrete
  consequence.

## Write procedures as instructions

For a how-to step, a runbook, or a command the reader will follow:

- One instruction per sentence. Write it as a command: "Install the
  component", not "the component must be installed".
- Put the condition or warning before the step it guards: "To delete the
  document, click Delete." "If hot oil touches your skin, injuries can occur."
- Use the active voice and name the actor. Passive is acceptable only when
  the actor is unknown or does not matter.
- Put the common case first and the exception after it.
- Do not call a step simple, easy, or quick. If it were, the reader would not
  need the instruction.

Split a sentence that carries two thoughts. Keep a longer sentence that
carries one thought with its condition or consequence. A document in which
every sentence is clipped to the same length hides the relationships between
facts.

## Check for empty claims

Try the sentence in an unrelated project. If it still fits, identify the
specific change or consequence the reader needs. Omit the sentence if the
surrounding text already says it.

> The new error message marks a major step forward.

> The error now names the row and field to correct.

Use the second version only when the source establishes that behavior.

## Settle a term in the project's glossary

When a term is unsettled and the artifact will outlive the conversation,
propose it in the repository's glossary, such as a `GLOSSARY.md` or a terms
section in its documentation, rather than defining it inline in several
places.

## Sources and limits

Reviewed October 27, 2026. These sources supplied specific checks. This
reference selects from them and does not adopt any of them whole.

- [ASD-STE100 Simplified Technical English](https://www.asd-europe.org/standards-specifications/simplified-technical-english/)
  (ASD, Issue 9, 2025, free of charge) supplied the rules on one instruction
  per sentence, the condition before the step, keeping the articles, and one
  meaning per word.
  Its controlled dictionary and fixed sentence-length limits are not adopted.
  The standard was written for aerospace and defence maintenance
  documentation, and this reference takes checks from it rather than
  complying with it.
- [Google developer documentation style guide](https://developers.google.com/style)
  supplied the imperative, active-voice, and condition-first conventions
  for procedures.
- [Peter Yang's no-ai-slop](https://github.com/petergyang/no-ai-slop) (MIT)
  inspired the check for empty claims.
- [Matt Pocock's wait-what](https://github.com/mattpocock/skills/blob/main/docs/productivity/wait-what.md)
  supplied the project-glossary pointer and the observation that naming the
  reader's state ("you lost me") asks for context, while naming the output
  ("be concise") produces clipped text that is shorter and no clearer.
- [pstack `technical-writing`](https://github.com/cursor/plugins/blob/main/pstack/skills/technical-writing/SKILL.md)
  supplied the Global English ambiguity checks.
