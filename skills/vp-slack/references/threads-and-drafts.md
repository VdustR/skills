# Threads And Drafts

## Threads

- A reply needs its parent's `ts` as `thread_ts`. Get it by reading the
  channel and matching the parent's author and text; the newest message in a
  busy channel can belong to someone else.
- A thread exists only after its parent is posted, so drafts for replies come
  after the parent is sent.
- `reply_broadcast: true` copies the reply into the channel; use it only on
  request.
- Permalink id: `p` followed by the `ts` without its dot.

## Drafts

Wording is drafted and approved in the conversation with the user. A Slack
draft is created afterwards, from the approved text, only to carry it to a
composer where tier 3 or tier 4 adds files and sends.

| Fact | Evidence |
| --- | --- |
| The connector's draft tool writes a thread draft with `thread_ts` | verified |
| It also writes a channel draft | observed |
| One attached draft per channel and per thread; another fails with `attached_draft_exists` | tool description |
| The draft shows in the web client and desktop composers | verified |
| A connector send with `draft_id` deletes the draft | verified |
| A table in a draft stays pipe text | verified |

### Open a draft

- Channel draft: open the channel.
- Thread draft: click the parent's "N replies & 1 draft" link (verified), or
  use **Drafts & sent** and edit it (observed).

Compare the composer with the approved text before adding files. If they
differ, fix the text in the conversation and replace the Slack draft.

### Remove a draft this run made

- Without the app: connector send with that `draft_id`. This also posts the
  send's own text, so use it only when that message is wanted.
- In the app: empty the composer (select all, delete), then leave the
  conversation; the empty draft is dropped (verified in the web client).
  Do not type into the composer to clear it.

A draft the run did not make belongs to the user; ask before changing it.
