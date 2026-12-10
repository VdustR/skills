# Verification

A successful send proves delivery, not appearance. Check both.

## Read back

Read the channel or thread with the connector after sending.

- Confirms author, `ts`, thread placement, resolved mentions (`<@U…|Name>`),
  and attached files (`Files: probe.png …`). The concise response format
  omitted the file list; use the detailed one (verified).
- Does not show rendering. The read-back is a mrkdwn-like text: `**bold**`
  sent through the connector reads back as `*bold*`, a table reads back as
  pipes, and a broken link reads back as an odd URL. Do not judge formatting
  from it.
- Find the message by author and text; record its permalink for the report.

## Screenshot

Prefer the web client: it needs no screen takeover.

- **Web client:** open
  `https://app.slack.com/client/<team-id>/<channel-id>/thread/<channel-id>-<ts>`
  in the user's signed-in browser. Workspace permalinks redirect to the
  desktop app instead (verified 2026-12-10).
- **Desktop app:** take a window screenshot after the send.
- In long messages, scrolling by mouse wheel may not move the pane; scroll an
  element into view by reference instead.

Check lists, nested items, bold labels, links, mentions, dates, tables, code
blocks, link previews, and that each message has the approved number of
attachments.

## Report

State what was sent, where (message links), how each claim was checked
(read-back or screenshot), and anything that rendered differently from the
approved draft.
