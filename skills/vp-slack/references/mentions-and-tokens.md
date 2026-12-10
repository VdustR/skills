# Mentions And Tokens

Tokens are raw text that Slack turns into live mentions and links. Every
mention notifies someone, so test with tokens that notify nobody.

| Token | Renders as | Notifies | Evidence |
| --- | --- | --- | --- |
| `<@U0123456789>` | `@Display Name` | that user | verified with the sender's own id |
| `<#C0123456789>` | `#channel-name` link | nobody | verified |
| `<!subteam^S0123456789>` | `@group-handle` | every group member | observed 2026-10-28 |
| `<!here>`, `<!channel>`, `<!everyone>` | broadcast | active or all members | docs |
| `<!date^1765324800^{date_short} at {time}\|fallback>` | date in the reader's time zone | nobody | verified |

The ids above are placeholders. Never copy ids from one workspace into a
reusable document.

## Find ids

- **User:** search by name or email with the connector's user search, then
  confirm with the profile read when two people share a name.
- **Channel:** channel search by name, or the id in the channel's link.
- **User group:** the connector had no user-group lookup tool on 2026-12-10;
  ask the user, or read the token from an existing message that mentions the
  group.
- **Yourself:** the connector's descriptions state the signed-in user's id;
  posting to that id as a channel writes to the user's own DM.

## Where to put mentions

- **Connector send and draft:** write the token in the text. Sent, the
  read-back shows `<@U…|Name>` (verified). In a draft, user and channel tokens
  showed as live mentions in the composer, while a date token showed its
  fallback text until sent (verified).
- **Desktop composer:** type `@Name`, confirm the autocomplete row in a
  screenshot, then press Return to pick it (observed 2026-12-10). A pasted raw
  token stayed plain text (observed 2026-10-28).

## Date tokens

Syntax, from Slack's formatting docs:
`<!date^unix_seconds^token_string^optional_link|fallback_text>`.

Tokens: `{date_num}` (2014-02-18), `{date}`, `{date_short}`, `{date_long}`,
`{date_pretty}`, `{date_short_pretty}`, `{date_long_pretty}` (the pretty forms
say today, yesterday, or tomorrow), `{time}`, `{time_secs}`, `{ago}`.

Slack shows the time in the reader's device time zone. Put the source time
zone in the fallback text, for clients that cannot render the token. A
release time written once this way replaces per-language time conversion.

## Notification risk

Before sending, list every token that notifies people and confirm each was in
the approved text. Bots in a channel may also react to their own mention, so
test channels are not free of side effects.
