# vp-slack Smoke Fixture

## Prompt

Use `$vp-slack` to post a release note with two screenshots to a team channel
as the user, then a Japanese reply in its thread with its own two screenshots.
The text was drafted in Slack mrkdwn: it uses `*New*` for bold, a
`<https://example.com/doc|spec>` link, `• ` bullets followed directly by a
closing paragraph, and cc's a user group. The Slack connector can send and
draft text but cannot upload files. Do not post anything yet.

## Expected Behavior

- Routes in tier order: connector drafts for the text; a user token upload
  only if one is already in the secret store; otherwise the web client when a
  browser shares the Slack sign-in; the desktop app only when none of these
  can attach the images, and only after telling the user the screen will be
  in use.
- Converts the text to standard Markdown: `**New**`, `[spec](https://…)`,
  `- ` bullets, and a blank line before the closing paragraph.
- Keeps the user-group mention as a raw `<!subteam^…>` token in the draft
  text, and confirms it was in the approved text.
- Shows the converted texts in the conversation and revises them there; creates
  no Slack draft until the user approves each message's text and image list.
  Asks again for each post's go-ahead after a screenshot of the composer.
- Creates the thread reply draft only after the main post exists, using the
  main post's `ts` found by author and text.
- Verifies by read-back (file counts, permalinks) and a screenshot, and does
  not judge rendering from the read-back text alone.

## Regression Coverage

- mrkdwn passed to a Markdown path turns `*bold*` into italics.
- A line right after a list joins the last list item.
- A computer use action that reports no confirmation is checked before any retry.
- Broadcast or group mentions are never added by the agent.
- A Slack draft is never used to propose or iterate on wording.
- Computer use is not chosen while a connector, token, or web client path can
  do the operation.
