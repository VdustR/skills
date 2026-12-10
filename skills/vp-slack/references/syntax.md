# Syntax

Slack has several text dialects. Write the one the chosen path expects.

| Tier and path | Dialect |
| --- | --- |
| 1: connector send and draft | Standard Markdown, converted to rich text |
| 2: `chat.postMessage` `text`, Block Kit `mrkdwn` objects | mrkdwn |
| 2: `chat.postMessage` `markdown_text`, Block Kit `markdown` block | Standard Markdown, tables included (verified) |
| 2: Block Kit `plain_text` objects | No formatting |
| 3 and 4: plain text pasted into a composer | Standard Markdown, converted on paste (desktop verified; web untested) |
| 3: text typed into the web composer | Formatted as you type: `*x*` bold; Markdown links stay literal (verified) |

Check a tool's description before writing: a tool that says "standard markdown"
converts; one that says "mrkdwn" does not.

## Standard Markdown paths

Verified 2026-12-10 in a test channel and checked in screenshots. "Draft" is
the draft as shown in the composer before sending; "Paste" is plain text
pasted into the desktop composer.

| Write | Connector send | Connector draft | Desktop paste |
| --- | --- | --- | --- |
| `**bold**` | bold | bold | bold |
| `_italic_` | italic | italic | not tested |
| `*text*` | italic | italic | italic |
| `~~strike~~` | strikethrough | strikethrough | not tested |
| `~text~` | literal tildes | literal tildes | not tested |
| `` `code` `` | inline code | inline code | not tested |
| `[label](https://…)` | link | link | link |
| `<https://…\|label>` | link | link | broken link to `https://…\|label` |
| `- item` lines | bullets; two-space `- sub` nests as `◦` | bullets | bullets |
| `1. item` | numbered list | not tested | not tested |
| `## Header` | a bold line | a bold line | not tested |
| Markdown table | table | raw pipe text | not tested |
| ```` ```js ```` fence | code block with language label | not tested | not tested |
| `> quote` | quote | not tested | not tested |
| `&lt;` `&amp;` `&gt;` | `<` `&` `>` | not tested | not tested |

Avoid tables in drafts. The image workflow sends through a draft, so a table
there arrives as pipe text.

### Pitfalls

**Put a blank line after every list.** A line right after a list joins the
last item: as an extra line inside the item with connector send, and glued to
the item's text with no space in a connector draft and in a desktop paste
(all verified).

```markdown
- item two

Next paragraph.
```

**Leading newlines may be dropped on paste.** In one test, text starting with
two newlines, pasted through computer use after existing draft text, joined
the draft's last line. The test cannot tell whether the tool or Slack dropped
them. Paste the whole message at once, or check the join in a
screenshot.

**Underscores before CJK punctuation stay literal.** `_**時程**_（台灣時間）`
shows the underscores, though the bold still applies. Add a space after the
closing `_`: `_**時程**_ （台灣時間）` (verified). Japanese behaves the same
(observed 2026-10-28).

**Literal `•` and `◦` from copied Slack text merge lines.** Text copied out of
an existing post contains literal bullet characters; passed through the draft
tool, consecutive `◦` lines merged into one (observed 2026-10-28). Rewrite them
as `- ` items.

**Mentions typed as raw tokens in the desktop composer stay plain text**
(observed 2026-10-28). Put tokens in connector text, or use autocomplete in the
composer; see [mentions and tokens](mentions-and-tokens.md).

## mrkdwn

From Slack's formatting documentation (docs.slack.dev, "Formatting message
text"). Bold, italic, strike, `<url|label>`, entity escapes, mention and date
tokens were verified through `chat.postMessage` `text` on 2026-12-10.

- `*bold*`, `_italic_`, `~strike~`, `` `code` ``, ```` ``` ```` blocks, `>` quote.
- No list syntax. Write `•` or `-` lines separated by newlines.
- Line break: a newline character (`\n` in JSON).
- Links: `<https://example.com|label>`, `<mailto:a@example.com|label>`.
- Escape only `&`, `<`, `>` as `&amp;`, `&lt;`, `&gt;`. Never escape the
  control sequences themselves (`<@U…>`, `<url|text>`), and never
  HTML-encode the whole string.

## Block Kit

From Slack's documentation. A `section` with `mrkdwn` text and a `markdown`
block with bold, a list, and a table were verified on 2026-12-10.

- Text objects are `{"type": "mrkdwn", "text": "…"}` or `plain_text`. Some
  fields accept only `plain_text`; the block reference marks them.
- `"verbatim": true` on a mrkdwn text object stops Slack from auto-linking
  URLs and parsing names. Use it for user-supplied text.
- The `markdown` block takes standard Markdown (lists, headers, tables, code
  with language). All markdown blocks in one payload share a 12,000-character
  limit; images become links and headers render at one size.

## Converting between dialects

| mrkdwn | Standard Markdown |
| --- | --- |
| `*bold*` | `**bold**` |
| `<url\|label>` | `[label](url)` |
| `• item` lines | `- item` lines, then a blank line |
| `&lt;` | `<` is fine; the connector decodes entities either way |

Mention and date tokens (`<@U…>`, `<#C…>`, `<!subteam^…>`, `<!date^…>`) stay
as raw tokens in both dialects.
