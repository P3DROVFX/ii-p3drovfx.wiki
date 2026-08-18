# Video Editor

Just finished a screen recording and need to chop off the awkward first three seconds? That's exactly what the **Video Editor** is for. It's a lightweight editing surface built right into the shell — preview, trim, crop, compress, save — so quick cleanups never require launching a full desktop video editor.

Under the hood, the interface is pure Quickshell with Qt Multimedia for playback, while **FFmpeg** does the actual processing.

## Quick start

1. Finish a screen recording (**Ctrl + Alt + R** to start/stop fullscreen, or **Super + Shift + R** for a region) — a *"Recording finished — edit it?"* popup appears. Click **Edit Video**.
   * Or open the editor any time from the Dashboard's **Video Editor** Quick Toggle and drag any video file in.
2. **Trim** — drag the two timeline handles; playback loops inside the kept range so you always preview the final cut.
3. **Crop** — drag directly on the preview, or start from an aspect preset (16:9, 9:16, 4:3, 1:1).
4. **Compress** — set the quality slider and watch the estimated output size.
5. Click **Save Copy** (writes `<name>_edited_1.mp4` next to the original) — or **Save and Replace** if you're sure. You can close the editor immediately; a notification reports when processing finishes.

---

## Getting a video in

**From the Dashboard** — a dedicated *Video Editor* Quick Toggle opens the editor empty. Load a video by dragging it anywhere onto the window (the whole empty editor is a drop target) or via **Browse Files** (filters MP4, MKV, WebM, AVI, MOV). This makes the editor a handy general-purpose video utility, not just a recording companion.

**After a recording** — when a screen recording finishes, the recorder hands the file path back to Quickshell (via the `launchVideoEditor` IPC handler), and a small **"Recording finished — edit it?"** popup appears on the focused monitor, respecting the bar and notification positioning. One click on **Edit Video** opens the full editor with the recording loaded. Ignore it and it dismisses itself after ~8 seconds (paused while you hover); opening a major shell surface like the Dashboard also politely dismisses it.

One deliberate detail: the video is *not* loaded while only the popup is visible — the source is assigned only when the full editor opens. No recorded audio suddenly looping in the background while you're still deciding.

---

## Editing

### Preview and playback

Playback starts automatically and **loops inside the current trim range**, so you're always previewing exactly what will be exported. **Space** (or the button) toggles play/pause; **Esc** closes the editor, stopping playback completely.

### Trim

Two handles on the timeline set the start and end. Dragging a handle seeks to that boundary live, and playback bounces back to the start of the range when it hits the end. Clicking elsewhere on the timeline seeks — the playhead is independent from the trim handles, so the same strip works as both trim control and seek bar.

### Crop

Cropping happens visually on the preview: the discarded area darkens, the kept area stays bright. Move it, resize it, reset it, or start from an aspect preset — **Free**, **16:9** (desktop/YouTube), **9:16** (Shorts/Reels), **4:3**, **1:1** — which centers the crop while keeping as much of the frame as possible, and remains adjustable afterward.

The crop you see is in UI coordinates; before encoding, it's converted proportionally back into the native video resolution (and snapped to even dimensions for encoder compatibility). What you crop is what FFmpeg crops — at real pixels.

### Compress

A quality percentage from **10% to 100%**: at 100% the editor encodes at its best quality (CRF 18), and lower values progressively raise the CRF for smaller files. The editor shows the current file size next to an **estimated output size** — and the estimate is smarter than simple math: the backend probes the input and encodes short representative sample segments with the actual export profile to predict the result. Still treat it as an estimate; real output depends on content, motion, and what survives the trim.

---

## Saving

* **Save Copy** — keeps the original untouched and writes the edit next to it as `<name>_edited_1.mp4` (incrementing the suffix until a free name is found). Perfect for experimenting.
* **Save and Replace** — overwrites the original, but *safely*: FFmpeg writes to a temporary output first, and only a successful result is moved over the source. A crash mid-encode can never eat your recording.

Processing runs outside the editor window, so you can close the editor immediately — desktop notifications (*Editing Video…*, *Video Edited*, *Video Saved*, *Video Edit Failed*) report progress and completion. On failure, the notification points at the processing log in `/tmp/video_edit.log`.

---

## From recording to editor

The editor is the natural endpoint of the shell's recording pipeline: both supported backends — **wf-recorder** and **OBS Studio** — hand their finished files straight into the edit prompt, and region recordings started from the [[Region Selector|Screenshot-Editor]] arrive the same way. The recording system itself (backends, hardware encoders, region + audio capture, pause/resume, OBS WebSocket control) is documented in [[Screen Capture & Recording|Screen-Capture-and-Recording]].

---

## Looks like it belongs

The editor derives its surfaces, containers, borders, typography and rounding from the shared Material 3 appearance system, and respects your transparency settings — it feels like part of the shell, not a bolted-on external app.

## Configuration

Editing choices (trim, crop, compression) are per-video, inside the editor itself. Recording-related options — record path, backend selection, notifications, GPU acceleration, codec, bitrate, frame rate — live in **Settings → Screenshots & Recording**.

## Dependencies

| Tool | Used for |
|------|----------|
| Qt Multimedia | Preview and playback |
| FFmpeg + `ffprobe` | Crop, trim, encoding, size estimation |
| Python 3 | The processing backend (`scripts/videos/compress_video.py`) |
| `kdialog` / `zenity` | The file picker |
| wf-recorder / OBS Studio | The recording backends feeding the editor (optional — either one suffices) |

---

## Under the hood

| File | Role |
|------|------|
| `modules/ii/videoEditor/VideoEditor.qml` | The full editing window: loading, playback, drag-and-drop, timeline, trim handles, crop UI, presets, compression, save actions |
| `modules/ii/videoEditor/VideoEditorPopup.qml` + `VideoEditorPopupContent.qml` | The lightweight post-recording prompt: monitor placement, bar-aware margins, hover-aware timeout, popup→editor transition |
| `GlobalStates.qml` | Transient state (`videoEditorPopupOpen`, `videoEditorOpen`, `videoEditorPath`) and the `launchVideoEditor` IPC handler |
| `scripts/videos/compress_video.py` | The FFmpeg backend: ffprobe probing, coordinate conversion, CRF mapping, sample-based size estimation, safe replacement, notifications, logging |
| `scripts/videos/record.sh` + `obs_control.py` | The recording side — see [[Screen Capture & Recording|Screen-Capture-and-Recording]] |

---

## Related pages

* [[Screen Capture & Recording|Screen-Capture-and-Recording]]
* [[Screenshot Editor|Screenshot-Editor]]
* [[Sidebar Dashboard|Sidebar-Dashboard]]
* [[System Integration|System-Integration]]

[← Back to Home](Home)
