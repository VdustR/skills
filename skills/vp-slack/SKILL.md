---
name: vp-slack
description: >-
  Send, draft, format, and check Slack messages as the signed-in user, with
  mentions, links, threads, and attached images or files. Use when an agent
  must post or prepare a Slack message, attach a screenshot to one, write
  Slack formatting (standard Markdown, mrkdwn, Block Kit text, mention and
  date tokens, escaping), or confirm how a posted message rendered. Routes
  every operation through a fixed order: Slack connector first, then a Web API
  token, then the web client in a browser, and computer use as the fallback.
  Boundary: grants no permission to post; does not decide what a message
  says; vp-interaction-routing owns general automation tool choice.
---

# Slack

## Decision tree

Walk the tree for each operation in the task: text, each attachment, the
send itself, and the check afterwards. Stop at the first path that can do the
operation with the identity the user wants. Never skip to a later tier
because it is familiar.

```text
What does this operation need?
│
├─ Read, search, look up an id
│   ├─ Connector present ─────────────────────► 1. Slack connector
│   └─ No connector ──────────────────────────► 2a → 3 → 4
│
├─ Post as an app or bot, not as the user ────► 2b. Bot token or webhook
│                                                  (only with the user's credential)
├─ Text only, as the user
│   ├─ Connector present, "Sent using" line OK ► 1. Connector send
│   ├─ Connector present, the line not wanted ─► 1. Connector draft of the
│   │                                              approved text, then 3 or 4
│   │                                              sends
│   └─ No connector ──────────────────────────► 2a → 3 → 4
│
└─ Files or images, as the user
    ├─ User token with files:write already in
    │  the user's secret store ────────────────► 2a. Web API upload
    ├─ A browser shares the user's signed-in
    │  Slack session ──────────────────────────► 3. Web client: connector draft
    │                                              + file input + Send
    └─ Otherwise ─────────────────────────────► 4. Computer use fallback:
                                                   connector draft + paste
                                                   + Send in the desktop app
```

| Tier | Path | Posts as | Files | Needs the screen | Evidence |
| --- | --- | --- | --- | --- | --- |
| 1 | Slack connector (MCP) | user, with a "Sent using" line | no | no | verified |
| 2a | Web API, user token | user | yes | no | verified |
| 2b | Web API bot token, incoming webhook | app | bot token only | no | docs |
| 3 | Web client in a browser | user | yes | a browser tab | verified |
| 4 | Desktop app through computer use | user | yes | yes, takes it over | verified |

Tier 2a sits before tier 3 because an API call needs no browser; it applies
only when the user already holds a suitable token. Details, prerequisites, and
the tools for each tier: [paths](references/paths.md).

## References

Read only what the next step needs.

| Step | Read |
| --- | --- |
| Writing the text for the chosen path | [syntax](references/syntax.md) |
| Mentioning people, groups, channels, or dates | [mentions and tokens](references/mentions-and-tokens.md) |
| Thread replies and drafts | [threads and drafts](references/threads-and-drafts.md) |
| Link preview cards | [links and unfurls](references/links-and-unfurls.md) |
| Tier 3 steps | [web client](references/web-client.md) |
| Tier 4 steps | [computer use](references/computer-use.md) |
| Checking the result | [verification](references/verification.md) |
| A worked run with a screenshot and a localized reply | [example](references/example-post-with-screenshot.md) |

## Rules

A message goes out under the user's name, may notify many people, and stays
seen after deletion.

- **Draft in the conversation first.** Write and revise every message with
  the user in this session, not in Slack. Create a Slack draft only after the
  user approved the text here, and only as a delivery step: to attach files
  in tier 3 or 4. A Slack draft is never
  the place to propose or iterate on wording.
- **Approval.** Before anything is sent, the user has seen the destination,
  the exact text, and the attachment list of that message. One approval
  covers one message, unless the user approved a set with every text in it.
- **No send-then-fix.** When the composer shows something other than what was
  approved, fix the text in the conversation, then replace the Slack draft.
- **Notifications.** Add no `<!here>`, `<!channel>`, `<!everyone>`, user-group,
  or other-user mention that the user did not write into the approved text.
- **Tests.** Try formatting only in a test channel the user named or in the
  user's own DM, with tokens that notify nobody.
- **Drafts.** Remove only drafts this run made; ask about any other.
- **Screen.** Tell the user before tier 4 takes over the screen. Before every
  send in tiers 3 and 4, confirm the conversation and thread in a screenshot.
- **Clipboard.** If computer use pastes through it, restore it afterwards.
- **Credentials.** Read tokens from the user's secret store at run time; never
  print them or put them in a command line.

## Run

1. **Resolve the target.** Workspace, channel id, and for a reply the parent's
   `ts`. Collect every message's text and its files in order.
2. **Route** each operation with the decision tree.
3. **Draft in the conversation.** Write each message here, in the dialect of
   the path that will carry it ([syntax](references/syntax.md)), with
   mentions as tokens. Revise it with the user until they approve the text
   and the file list. Nothing goes to Slack during this step.
4. **Deliver.** Text only: send the approved text through the chosen path.
   With files: put the approved text into a Slack draft, attach the files,
   take a screenshot, get the go-ahead, send. The agent sends; leave sending
   to the user only when they ask for that.
5. **Find the posted message** by author and text, record its `ts` and link.
   Post parents before their thread replies.
6. **Check** ([verification](references/verification.md)): read it back, count
   its files, and look at the rendering in a screenshot. Report links and any
   difference from what was approved.

## Pitfalls

- mrkdwn (`*bold*`, `<url|text>`) given to a Markdown path: `*bold*` turns
  italic.
- A line directly after a list joins the list's last item; leave a blank line.
- A Markdown table in a draft stays pipe text; only connector send renders it.
- A computer use action that reported no confirmation has often already
  landed; look before repeating it.
- Text read-back shows delivery and files, not how the message looked.
- Creating a Slack draft to show the user a proposal. Show it in the
  conversation; the Slack draft comes after approval.

## Related skills

- [`vp-interaction-routing`](https://github.com/VdustR/agent-plugin-vp-interaction-routing/tree/main/skills/vp-interaction-routing)
  when picking the browser tool in tier 3 or the computer use tool in tier 4.
- [`vp-clear-writing`](https://github.com/VdustR/skills/tree/main/skills/vp-clear-writing)
  when writing the message text.
- [`vp-recording`](https://github.com/VdustR/skills/tree/main/skills/vp-recording)
  when the screenshot to attach still has to be captured.
