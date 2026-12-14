# Paths

Every way an agent can reach Slack, in the order the decision tree tries
them. Each tier lists what it can do, what it needs, and how well that is
known.

Evidence labels:

- **verified**: tested live in a test channel on 2026-12-10 and checked in a
  screenshot or read-back.
- **observed**: seen during an earlier real post (2026-10-28 or 2026-12-10)
  but not rerun as a test.
- **docs**: from Slack's developer documentation (docs.slack.dev, read
  2026-12-10); not run.

## Tier 1: Slack connector

The hosted Slack MCP connector acts as the signed-in user. Its tool names
differ between clients; match by purpose.

| Purpose | Tool (as named in one client) | Notes |
| --- | --- | --- |
| Send | `slack_send_message` | Standard Markdown. `thread_ts`, `reply_broadcast`, `unfurl_app_links`, `draft_id`. Text only. |
| Draft | `slack_send_message_draft` | Channel or thread (`thread_ts`). One per conversation. Returns `draft_id`. |
| Schedule | `slack_schedule_message` | Posted on time into a thread, Markdown converted, with the "Sent using" line (verified). Cannot be edited through the API once scheduled; treat as a send. |
| Read | `slack_read_channel`, `slack_read_thread` | Text rendering, `ts`, tokens, file names. |
| Search | `slack_search_public`, `slack_search_public_and_private` | Messages. |
| Lookup | `slack_search_users`, `slack_search_channels`, `slack_read_user_profile` | Ids for tokens. |
| Other | reactions, canvases, channel members | Not covered by this skill. |

Verified behavior:

- A sent message carries a "Sent with" badge beside the name and a visible
  "Sent using @<app>" line under the text. A draft sent from the app carries
  neither.
- `draft_id` on a send deletes that draft.
- `unfurl_app_links: true` produced an installed app's link card; without it,
  links stayed bare.
- Send and draft convert Markdown differently; see [syntax](syntax.md).

No file upload. For files, the connector writes the already approved text as
a Slack draft, and tier 3 or tier 4 attaches the files.

## Tier 2a: Web API with a user token

A user token (`xoxp-`) acts as the user. Use this tier only when the user
already keeps such a token in their secret store; creating a Slack app to mint
one is a separate decision for the user. All of the following was verified on
2026-12-10 in a test thread, read back, and checked in a screenshot, unless
marked docs.

- **Check the token first:** `auth.test`. Its response header
  `x-oauth-scopes` lists the scopes; posting needs `chat:write`, files need
  `files:write`.
- **Keep the token out of process arguments:** inject it from the secret
  store into the environment, and pass the header on stdin, for example
  `printf 'Authorization: Bearer %s' "$TOKEN" | curl -sS -H @- https://slack.com/api/<method> …`.
- **Text:** `chat.postMessage` with `channel`, optional `thread_ts`, and one of:
  - `text`: mrkdwn. `*bold*`, `_italic_`, `~strike~`, `<url|label>` work;
    `**x**` stays literal; `&lt;` shows as `<`; `•` lines are plain lines.
  - `markdown_text`: standard Markdown, including lists, a header, and a
    table.
  - `blocks`: a `section` with a `mrkdwn` text object, and a `markdown` block
    (bold, lists, table) both rendered. Keep a `text` fallback for
    notifications (docs).
  The message carried no app badge and no "Sent using" line. The legacy
  `as_user` flag works only for classic apps (docs).
- **Unfurls:** a bare GitHub link unfurled by default, unlike connector send.
  Pass `unfurl_links: false` and `unfurl_media: false` to suppress (docs).
- **Files:** three calls; `files.upload` was sunset on 2025-11-12 (docs).
  1. `files.getUploadURLExternal` with `filename` and `length` in bytes.
     Returns `upload_url` and `file_id`.
  2. POST the raw bytes to `upload_url` with
     `Content-Type: application/octet-stream`; expect HTTP 200.
  3. `files.completeUploadExternal` with
     `files=[{"id": "<file_id>", "title": "…"}]`, `channel_id`, optional
     `thread_ts` and `initial_comment`. The file shows under its `title`.
     `initial_comment` is mrkdwn: `*x*` bold, `<url|label>` link, `**x**`
     literal. Without `channel_id` the file stays private, and the call can be
     made once; an upload never completed is discarded (docs).

## Tier 2b: Bot token or incoming webhook

Posts as an app, not as the user (docs). Use only when the user wants an app
identity and provides the credential.

- Bot token (`xoxb-`): `chat.postMessage` and the same file upload flow; the
  bot must be in the channel.
- Incoming webhook: text and Block Kit to one fixed channel; no files, no
  reading back.

## Tier 3: Web client in a browser

The Slack web client at `app.slack.com` in a browser where the user is signed
in. Steps: [web client](web-client.md).

| Tool | Session | Status |
| --- | --- | --- |
| Browser extension that drives the user's own browser (for example Claude in Chrome) | the user's live sign-in | verified: open thread, load draft, file input upload, Send |
| agent-browser with a dedicated profile | a copied or exported sign-in | untested |
| BrowserSkill (`bsk`) bound to a profile where the user is signed in to Slack | that profile's sign-in, through the BrowserSkill extension | untested |
| An in-app browser pane | not signed in; lands on the workspace sign-in page (verified) | not usable without the user signing in |

Verified behavior:

- A connector draft appears in the web client's composer.
- Uploading through the composer's file input attaches the file under its
  own name (`probe.png`); the desktop clipboard paste names it `image.png`.
- A message sent here carries no "Sent using" line.
- Workspace permalinks (`https://<workspace>.slack.com/archives/…`) redirect
  to the desktop app and open it; use the `app.slack.com/client/…` form.

## When the user wants to send it themselves

Not a tier: by default the text is agreed in the conversation and the agent
sends after approval. Only when the user asks to press Send themselves, put
the approved text into a connector draft, give them the file paths and their
order, and check the result with [verification](verification.md) after they
say it is sent.

## Tier 4: Desktop app through computer use

When no earlier tier can do the operation, follow the [desktop app
steps](computer-use.md). Text-only sends and pasted images were both
verified on 2026-12-10.
