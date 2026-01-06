# Temp Framed Overlay (Streamer.bot → OBS Browser Source)

This workspace contains a single Streamer.bot **Execute C#** action that:

- Creates an OBS **Browser Source** that plays a video.
- Renders one or more “tracks” (timed x/y/size frames) over or behind that video.
- Supplies avatar images + labels at runtime via Streamer.bot arguments.
- Caches a per-video overlay config under `%TEMP%\TempFrameOverlay`.

The overlay HTML/JS is written once at `Init()` and the entire temp folder is deleted at `Dispose()`.

## Requirements

- Streamer.bot with **OBS WebSocket** configured and connected.
- OBS Studio.
- A Streamer.bot action that runs the included **Execute C#**.

## Lifecycle

Streamer.bot calls these automatically:

- `Init()`
  - Creates `%TEMP%\TempFrameOverlay`.
  - Writes `index.html` and `overlay.js` (static overlay runtime).
- `Execute()`
  - Reads arguments (scene/video/json/etc.).
  - Writes/updates the cached per-video config *only when `TempFrameJSON` supplies tracks*.
  - Creates and positions an OBS Browser Source pointing at the overlay page.
  - Schedules cleanup (removing the OBS input) after `TempFrameTime` (or derived fallback).
- `Dispose()`
  - Deletes `%TEMP%\TempFrameOverlay`.

## Streamer.bot Arguments

### Required

- `TempFrameVideo` (string)
  - The video to play.
  - Can be a local path (recommended) or a URL.

### Recommended

- `TempFrameScene` (string)
  - Scene to create the Browser Source in.
  - If missing/empty, the script uses the current OBS scene.

### Timing / cleanup

- `TempFrameTime` (number/string)
  - Seconds before the OBS Browser Source is removed.
  - If not provided, the script derives a fallback by scanning the max frame time in:
    - `TempFrameJSON` (if provided) else
    - the cached per-video config
  - Derived fallback is `maxT + 3` seconds, minimum 5 seconds.

  ### Video playback

  - Video looping is always enabled.
  - The overlay uses a native `<video loop>` tag (plus JS fallbacks for OBS/CEF quirks).

### Browser source layout

All of these are optional and have defaults:

- `TempFrameWidth` (int) — default `500`
- `TempFrameHeight` (int) — default `350`
- `TempFramePositionX` (int) — default `1100`
- `TempFramePositionY` (int) — default `1000`

### Optional chroma key (single Browser Source)

If `TempFrameChromaKey` is not provided, chroma keying is disabled.

- `TempFrameChromaKey` (int/string)
  - Enables in-browser chroma keying of the video.
  - Accepts decimal (e.g. `65280`) or hex strings like `0x00FF00` / `#00FF00`.
- `TempFrameChromaSimilarity` (int) — default `400`
- `TempFrameChromaSmoothness` (int) — default `80`

### Avatars + labels (per track index)

Avatars and labels are **not cached**; they are passed at runtime and mapped by track index.

- `TempFrameAvatar0`, `TempFrameAvatar1`, … (string)
- `TempFrameAvatarName0`, `TempFrameAvatarName1`, … (string)

Rules:

- Track **0** receives `TempFrameAvatar0` and `TempFrameAvatarName0`, track **1** receives index 1, etc.
- Extra avatar/name args beyond the number of tracks are ignored.
- Labels are shown even if there is no avatar image.

Avatar values can be:

- A URL (`https://...`)
- A `file:///...` URL
- A filesystem path (the overlay runtime will convert to a `file://` URL)
- Base64 image data (the overlay runtime tries to auto-wrap common base64 into a `data:` URI)

## Overlay Config: `TempFrameJSON`

`TempFrameJSON` is optional.

- If it contains `tracks`, the script will **overwrite** the cached config for `TempFrameVideo`.
- If it does **not** contain tracks and there is **no cached config**, the script will fail the run (it will not invent default tracks).

### Minimal schema

```json
{
  "videoUrl": "file:///C:/path/to/video.mp4",
  "mime": "video/mp4",
  "tracks": {
    "TrackA": {
      "layer": "infront",
      "frames": [
        { "t": 0.0, "x": 0.50, "y": 0.70, "h": 0.20, "visible": true },
        { "t": 2.0, "x": 0.60, "y": 0.70, "h": 0.20 }
      ]
    },
    "TrackB": {
      "layer": "behind",
      "frames": [
        { "t": 0.0, "x": 0.20, "y": 0.50, "h": 0.18, "visible": true }
      ]
    }
  }
}
```

Notes:

- `x`, `y`, `h` support two modes:
  - **Normalized** when `<= 1` (e.g. `x: 0.50` means 50% of video width)
  - **Pixels** when `> 1`
- `x`/`y` are the **center point** of the avatar.
- `h` is the avatar **height** (width is derived from the image aspect ratio).
- `visible` is optional; defaults to visible.

### Tracks can also be arrays

This is accepted too:

```json
{
  "tracks": {
    "TrackA": [
      { "t": 0, "x": 0.5, "y": 0.7, "h": 0.2, "visible": true }
    ]
  }
}
```

### Optional video fields

The parser also accepts these keys (when present):

- `videoUrl` or `video.url`
- `videoPath` or `video.path`
- `mime` or `video.mime`

`TempFrameVideo` is still used as the **cache key**.

## Caching behavior

Cached per-video config lives at:

- `%TEMP%\TempFrameOverlay\<videoBaseName>.overlay.config.js`

Where `<videoBaseName>` is derived from the `TempFrameVideo` filename.

The cache file is written as JavaScript:

```js
window.__CFG__ = { ... };
```

This avoids browser `file://` fetch restrictions, because the overlay loads the config via a `<script>` tag.

## OBS behavior

- Creates an input of kind `browser_source`.
- Sets `reroute_audio` to `true`.
- Positions the scene item using `SetSceneItemTransform`.
- After the cleanup delay, removes the input with `RemoveInput`.

## Example: first-time run (writes cache)

Provide `TempFrameJSON` so the cache is created/updated:

- `TempFrameScene`: `MyScene`
- `TempFrameVideo`: `C:\media\clip.mp4`
- `TempFrameJSON`: (use schema above)
- `TempFrameTime`: `8`
- `TempFrameAvatar0`: `https://example.com/avatarA.png`
- `TempFrameAvatarName0`: `Alice`
- `TempFrameAvatar1`: `C:\images\avatarB.png`
- `TempFrameAvatarName1`: `Bob`

## Example: subsequent run (uses cache)

Omit `TempFrameJSON` and only provide runtime avatar/name arguments:

- `TempFrameScene`: `MyScene`
- `TempFrameVideo`: `C:\media\clip.mp4`
- `TempFrameTime`: `8`
- `TempFrameAvatar0`: `https://example.com/avatarA.png`
- `TempFrameAvatarName0`: `Alice`

## Troubleshooting

- Overlay shows video but no avatars/labels
  - Ensure the cached config for that video actually contains `tracks`.
  - Ensure you passed `TempFrameAvatarN` / `TempFrameAvatarNameN` for the correct track index.

- Nothing happens / action returns false
  - `TempFrameVideo` was missing/empty, or
  - there was no cached config and `TempFrameJSON` didn’t provide `tracks`.

- Local avatars don’t display
  - Prefer `file:///C:/...` URLs or pass a full local path (the overlay tries to convert it).
  - Some OBS/browser settings can restrict local file access.

## Where things live

- Script: the Streamer.bot inline action in the `Execute C#` file in this workspace.
- Temp output folder: `%TEMP%\TempFrameOverlay` (created in `Init()`, deleted in `Dispose()`).
