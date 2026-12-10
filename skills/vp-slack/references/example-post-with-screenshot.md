# Example: Bug Report With A Screenshot

A worked run: a bug report with one annotated screenshot in a team channel,
then a reply in its thread for readers of another language. Names, channels,
and numbers are fictional.

## Route

| Operation | Tier | Why |
| --- | --- | --- |
| Write and revise both texts with the user | the conversation | nothing touches Slack until approved |
| Look up the channel and the people to cc | 1 connector | read-only |
| Main post text into Slack | 1 connector draft | the image comes later; no "Sent using" line wanted |
| Attach the screenshot and send | 3 web client | the user's browser is signed in to Slack |
| Thread reply text into Slack | 1 connector draft with `thread_ts` | parent exists after step 5 |
| Attach and send the reply | 3 web client | same as above |
| Check | 1 connector read + 3 screenshot | files and rendering |

Had the browser not been signed in, the attach-and-send rows would move to
tier 4, after telling the user the screen will be in use.

## Main post (standard Markdown for the draft tool)

```markdown
:beetle: **CSV export downloads an empty file for date ranges over 90 days**

**`Steps`**
1. Open Reports and pick a range longer than 90 days.
2. Click Export CSV.

**`Expected`** a file with every row. **`Actual`** a file with only the header.

**`Scope`**
- All browsers tried.
- Started with the 3.2 release.

Details and logs: [tracking issue](https://example.com/issues/123)
cc <@U0123456789>
```

Notes on the text:

- Numbered and bulleted lists each end with a blank line.
- Labels use bold code (``**`Steps`**``), which rendered as bold inline code
  in a draft (observed).
- The cc is a token, so it becomes a real mention.

## Thread reply (Traditional Chinese, abridged)

```markdown
:beetle: **日期範圍超過 90 天時，CSV 匯出只有標題列**

_**影響範圍**_ （所有瀏覽器）
- 從 3.2 版開始。
```

The space between `_**影響範圍**_` and the full-width parenthesis keeps the
underscores from showing.

## Run

1. Draft both texts in the conversation and revise them with the user.
2. Approve: the user says yes to both texts and the screenshot mapping.
3. Put the main post's approved text into a connector draft.
4. Open the channel in the web client, upload `export-empty-annotated.png` through the
   composer's file input, screenshot, get the go-ahead, send.
5. Read the channel; find the post by author and text; record its `ts`.
6. Put the reply's approved text into a draft with that `thread_ts`; open the thread; send after the
   go-ahead (attach its own image the same way if it has one).
7. Read the thread: two messages, one file on the first. Screenshot both.
   Report the two links.
