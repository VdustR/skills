# Links And Unfurls

An unfurl is the preview card Slack adds under a message with a link. Cards
can add noise, leak a private document's title, or push the message off
screen. Decide per link whether the reader needs the card.

## Connector send

- By default, links did not unfurl: a GitHub pull request link and a plain
  website link both stayed bare (verified 2026-12-10).
- `unfurl_app_links: true` added the card from the GitHub app installed in the
  workspace (verified 2026-12-10). It only affects links handled by installed
  apps.

## Web client and desktop app

- Links in a message sent from the app unfurl as for any user message. Two
  GitHub pull request links produced cards from the desktop app (observed
  2026-12-10).
- Before sending, hover a card in the composer and choose **Remove link
  preview** to drop it (observed 2026-10-28).

## Web API posts (tiers 2a and 2b)

- A bare GitHub link posted with `chat.postMessage` and a user token unfurled
  by default, unlike connector send (verified 2026-12-10).

From Slack's unfurling docs; untested:

- `chat.postMessage` has `unfurl_links` (text content) and `unfurl_media`
  (images, video, audio). Set both to `false` to suppress all cards.
- A link whose label equals its URL without the protocol, such as
  `<https://example.com|example.com>`, is not unfurled.
- App unfurls come from the app answering a `link_shared` event, so their
  content depends on which apps the workspace installed.
