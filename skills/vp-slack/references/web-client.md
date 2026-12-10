# Web Client

Tier 3: attach files and send from `app.slack.com` in a browser that shares
the user's Slack sign-in. Verified on 2026-12-10 with a browser extension
driving the user's Chrome.

## Open the conversation

- Channel: `https://app.slack.com/client/<team-id>/<channel-id>`.
- Thread: append `/thread/<channel-id>-<parent-ts>`.
- Team id: open `https://app.slack.com/client`; it redirects to
  `/client/<team-id>/<last-channel>` (verified). The connector's message links
  use the workspace subdomain instead and do not show it.
- Do not open `https://<workspace>.slack.com/archives/…` links: they redirect
  to the desktop app and launch it.
- Wait a few seconds after navigating; the client loads in stages.

## Attach and send

1. **Put the approved text into a connector draft** in the same channel or
   thread. The wording was settled in the conversation; this is delivery.
   The web client shows it in that composer (verified). Without a connector,
   type into the composer and use Shift+Enter between lines; a plain Enter
   sends. Typed text is formatted as you type, not as Markdown: `*x*` turns
   bold, so a typed `**x**` keeps stray asterisks, and `[label](url)` stays
   literal (verified). Type plain text, or use the composer's toolbar.
2. **Find the composer's file input.** Each composer has a hidden
   `input[type=file]`; there is one for the channel and one in the thread
   pane. Pick the one inside the pane you are posting to.
3. **Upload** with the browser tool's file-upload action on that input. Do not
   click the attach button: it opens the operating system's file picker,
   which page automation cannot reach.
4. **Take a screenshot.** Check the pane header names the intended
   conversation, the text, each attachment thumbnail, and link previews.
5. **Get the go-ahead,** then click the composer's Send button.

## Reading the page

- Mouse-wheel scrolling may not move a Slack pane. Find the element and
  scroll it into view by reference, or read the composer through the
  accessibility tree.
- Message text in the accessibility tree may be incomplete; use a screenshot
  for rendering and the connector's read-back for content and files.

## Remove a draft this run made

Click the composer, select all, delete, then navigate to another
conversation. The draft was gone on return and nothing was posted (verified).

## Clean up

Close the tabs the run opened. Leave the user's own Slack tabs alone.
