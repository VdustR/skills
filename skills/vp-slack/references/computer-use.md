# Computer Use Fallback

Tier 4: drive the Slack desktop app through computer use when no earlier tier
can attach the files or send. Which computer use tool to run, and how, belongs
to `vp-interaction-routing` and the tool's own skill; this page covers only
what is specific to Slack.

Computer use can hold the user's screen, pointer, keyboard, and clipboard.
Say so before starting, and check that the user is not in the middle of using
Slack; if they are, wait or use tier 3.

## What to do in Slack

- **Open the conversation:** `slack://channel?team=<team-id>&id=<channel-id>`
  opens the channel in the desktop app (verified).
- **Open the thread:** click the parent's "N replies" link; with a connector
  draft it reads "N replies & 1 draft" and the thread opens with the draft
  loaded (verified).
- **Fill the composer:** the thread composer is "Reply to thread in
  <channel>". Paste or set the text; never type it, because a typed newline
  sends. Pasted plain text is converted as Markdown (verified). A PNG pasted
  from the clipboard attaches as `image.png` (verified); convert other image
  formats first.
- **Mentions:** pasted `<@U…>` tokens stay text. Type `@` and the name,
  confirm the suggestion, accept it (observed).
- **Before sending:** take a screenshot. Confirm the conversation, the thread,
  the text, the attachment count with finished thumbnails, and any link
  preview to keep or remove (hover the card, **Remove link preview**). Get the
  go-ahead for this message.
- **Send:** click the enabled Send button rather than pressing Return, so a
  stray focus cannot send from another composer. The channel and the thread
  each have one.
- A message sent from the desktop app carries no "Sent using" line (verified).

## After

- Restore the clipboard if the tool used it.
- Check the result with [verification](verification.md); a computer use
  action may report an unconfirmed outcome even when it landed, so read back
  before any retry.
- Leave the app where the user can find their place; mention what changed.
