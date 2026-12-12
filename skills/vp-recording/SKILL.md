---
name: vp-recording
description: >-
  Save still screenshots of software, before-and-after images, scripted
  browser walkthroughs with cursor and subtitles, demo videos, screencasts,
  GIFs, generated motion, or visual bug reproductions to disk. Browser capture
  and rendering are cross-platform. Native windows require macOS.
  For interactive sign-in, a still behind a login needs a display. Route
  narrative films to vp-product-demo-film, re-runnable nonvisual reproductions
  to vp-minimal-repro, and GitHub attachments to vp-github.
---

# Capture

Choose a path for the requested file. For a narrative film, plan the story
with `vp-product-demo-film` first. Use `references/subtitles.md` to separate
viewer copy from production notes.

| Capturing | Path | Unattended |
|---|---|---|
| A still image of a running interface | Screenshot straight to a file. Read `references/still-capture.md`. Native windows are macOS only | Yes, apart from one interactive login |
| A web app being used | Headless browser driven by a script. Read `references/web-demo.md`. | Yes |
| Generated or mathematical motion, no interaction | Deterministic frame render. Read `references/generated-video.md`. | Yes |
| A native app or anything outside a browser, on macOS | Window-scoped screen capture. Read `references/macos-window-capture.md`. | Capture yes, driving no |

Add only the overlays that clarify the requested evidence:

- Read `references/cursor-and-clicks.md` when pointer movement or click targets
  are the focus.
- Read `references/keycast.md` when shortcuts or typed input are the focus.
- Read `references/subtitles.md` when the recording needs explanation, steps, or
  an accessible text track.

Run `scripts/annotation-poc.cjs <output-directory>` to preview all three layers
in a self-contained Konami Code walkthrough. It writes an H.264 MP4 and a WebVTT
sidecar and uses the same Playwright and ffmpeg dependencies as the browser path.

Run `scripts/screencast-poc.cjs <output-directory>` before relying on a browser
build you have not recorded with. It fails when screencast frames are cropped or
an encoded clip does not match the time it recorded, and it shows the
lossless-frame path, scene cuts, and a caption added in post.

Read `references/encoding.md` before delivering a video: default output settings
decide whether it plays inline or downloads as a blob. Its size-ceiling table
applies to a still as well.

## Check the environment before capturing

Check the selected path's dependencies before recording. Follow installation
and permission rules for missing tools.

The bundled JavaScript helpers use Bun when available and Node.js otherwise.

| Path | Depends on |
|---|---|
| Still of a web UI | Supported lossless original export in the authorized session, or a JavaScript runtime and Playwright with a browser binary. No ffmpeg. A display too, but only when the capture needs an interactive login |
| Still of a macOS window | Screen Recording permission for the calling process, and Swift for the bundled window-id script or a desktop automation tool that lists window ids. An accessibility-capable automation tool as well, if the paired text assertion is read from the window rather than written by hand |
| Browser walkthrough | JavaScript runtime, Playwright with a browser binary, ffmpeg with H.264 |
| Generated render | JavaScript runtime, Playwright with a browser binary, ffmpeg with H.264 |
| macOS window capture | Screen Recording permission for the calling process, and ffmpeg for verifying and converting the `.mov`. Window-id lookup needs either Swift for the bundled script or a desktop automation tool. An input tool as well, but only if the app has to do something on camera |

## Choose the session

Prefer a supported original export from the authorized session for stills.
Honor tool restrictions and stop at security denials. If export is unavailable,
use the browser path for web content and window capture for native macOS apps.

- Without interactive login, a browser can record headlessly without moving
  the user's pointer. For a one-time interactive login, keep the same visible
  window and display throughout the capture. See `references/still-capture.md`
  for disposable profiles and when a later capture can run headlessly.
- Use `vp-agent-browser-session` for profiles that must persist beyond the task
  or need complete Chrome state such as IndexedDB, service workers, or SSO.
- To drive a native app, prefer the session's computer-use tool, then Peekaboo.
  Read current help. If neither is available, use a browser when possible or
  ask the user to drive the app. Passive recording needs no input tool.
  A visible system cursor takes control of the user's pointer. Background
  accessibility actions leave no visible cursor. A virtual display captures
  its own windows.

## Verify the saved file

Inspect every result before delivery. For a still, check type and decoded
dimensions, then view the original and intended display size. Confirm the
window and state. Pair the image with a text assertion from the same state
after the expected result appears. Use the page or the target window's
accessibility tree. If native accessibility is unavailable, describe what
the image shows by hand. See `references/still-capture.md`.

For video, check the opening, actions, cursor targets, and final state.

Derive the sampling rate from the duration so the sheet spans the whole file. A
fixed `fps=2` into a 4x2 tile covers the first four seconds and nothing else,
which reads as a failed recording when the action starts at ten seconds.

```bash
# Twelve moments spread across the whole file
DUR=$(ffprobe -v error -show_entries format=duration -of csv=p=0 out/demo.mp4)
ffmpeg -y -i out/demo.mp4 -vf "fps=12/$DUR,scale=420:-1,tile=4x3" -frames:v 1 /tmp/grid.png

# A specific moment at full resolution
ffmpeg -y -i out/demo.mp4 -ss 12.5 -frames:v 1 /tmp/frame.png
```

Crop to the region that changes before scaling. A full application window at
420 pixels wide is too small to read the text that proves the action worked.

Confirm the file holds real frames rather than samples.

```
nb_frames / duration
```

A frame-rendered file lands on its target rate almost exactly, so anything under
it means dropped frames. Real-time recorders are variable rate and legitimately
land well below their timebase: `screencapture` averaged 38 fps against a 60 fps
timebase in one measurement. Watch instead for change-aware sampling, which drops
much further. Peekaboo's live capture kept 1 frame across 4 seconds on a static
region. Treat single-digit effective fps as a sampled file rather than a rate
below the timebase.

A file built from held frames, such as an encoded screencast, reports its target
rate however wrong its timing is. Compare its duration with the wall-clock time
it recorded instead.

```bash
ffprobe -v error -show_entries stream=width,height,r_frame_rate,nb_frames \
  -show_entries format=duration,size -of default=noprint_wrappers=1 out/demo.mp4
```

## Never capture the wrong pixels

For native capture, select the exact window ID and compare it with the ID
in the tool's structured output. A rectangle can capture an overlapping
window. A process or app name can select a different window. When another
person's content might appear, read both `references/macos-window-capture.md`
and `references/still-capture.md` before capture.

Inspect the file before attaching it to GitHub. Repository visibility and
later references can expand access. Discarding a draft cannot reliably recall
the upload. See `vp-github` for attachment handling.

## Related skills

- [`vp-product-demo-film`](https://github.com/VdustR/skills/tree/main/skills/vp-product-demo-film)
  when the recording needs a product story and coordinated editorial beats.
- [`vp-clear-writing`](https://github.com/VdustR/skills/tree/main/skills/vp-clear-writing)
  when choosing which text belongs in captions and other overlays.
- [`vp-github`](https://github.com/VdustR/skills/tree/main/skills/vp-github) when
  the finished image or recording must appear in an issue or pull request.
- [`vp-agent-browser-session`](https://github.com/VdustR/skills/tree/main/skills/vp-agent-browser-session)
  when the login behind a capture needs a managed profile that outlives the task.
- [`vp-minimal-repro`](https://github.com/VdustR/skills/tree/main/skills/vp-minimal-repro)
  when a bug capture also needs a re-runnable reproduction.
