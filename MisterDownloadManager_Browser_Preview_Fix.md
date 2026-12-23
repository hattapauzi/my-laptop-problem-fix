# Mister Download Manager Interrupting Browser PDF & Media Previews

Fix for Mister Download Manager (MDM) automatically capturing PDF links and other browser-previewable media files instead of letting Chromium-based and Firefox-based browsers open them in their built-in viewers/players.

## Environment

- **OS:** Arch Linux / CachyOS
- **App:** Mister Download Manager (`~/.local/bin/MisterDownloadManager-0.5.2-linux-x86_64.AppImage`)
- **Config / state file:** `~/.local/share/misterdownloadmanager/downloads.json`
- **Browsers:** Chromium-based (Helium, Brave) and Firefox-based (Zen Browser) with the MDM browser integration extension

## Symptom

Opening or copying a link to a `.pdf` file (or other media files that browsers can natively preview/play) triggers Mister Download Manager to intercept and auto-download the file instead of opening it in the browser's built-in viewer.

## Root Cause

Mister Download Manager stores its single source of truth for auto-captured file extensions in `~/.local/share/misterdownloadmanager/downloads.json` under `settings.auto_types` (a space-separated list of extensions). Both the desktop app (including clipboard monitoring via `clipboard_autostart`) and the browser extensions (which query the running MDM instance over native messaging / local IPC) use this list.

Even with `settings.capture_opened` set to `false` ("Also take files the browser would open"), `settings.auto_types` still includes `PDF` and browser-playable audio/video formats by default, causing MDM to capture downloads and copied links matching those extensions.

## Fix

Stop Mister Download Manager before editing `downloads.json` (otherwise the running app will overwrite the file on save/exit), remove the browser-previewable extensions from `settings.auto_types`, and restart MDM.

### 1. Stop Mister Download Manager cleanly

```bash
pkill -TERM -f MisterDownloadManager
```

Verify it has exited before modifying the file:

```bash
pgrep -af MisterDownloadManager
```

### 2. Remove browser-previewable types from `settings.auto_types`

Remove the following 15 file types from `settings.auto_types` in `~/.local/share/misterdownloadmanager/downloads.json` (standard web image and text formats such as `PNG`, `JPG`, `GIF`, `WEBP`, `AVIF`, `SVG`, `TXT`, and `HTML` are already excluded by default):

- **Documents:** `PDF`
- **Audio:** `AAC`, `FLAC`, `M4A`, `MP3`, `OGG`, `OPUS`, `WAV`
- **Video:** `M4V`, `MKV`, `MOV`, `MP4`, `OGM`, `OGV`, `WEBM`

```bash
python3 -c '
import json
path = "/home/hatta/.local/share/misterdownloadmanager/downloads.json"
with open(path, "r", encoding="utf-8") as f:
    data = json.load(f)

remove = {
    "PDF",
    "AAC", "FLAC", "M4A", "MP3", "OGG", "OPUS", "WAV",
    "M4V", "MKV", "MOV", "MP4", "OGM", "OGV", "WEBM",
}
old_types = data["settings"]["auto_types"].split()
data["settings"]["auto_types"] = " ".join(t for t in old_types if t.upper() not in remove)
data["settings"]["capture_opened"] = False

with open(path, "w", encoding="utf-8") as f:
    json.dump(data, f, indent=2)
'
```

*(Alternatively, these extensions can be removed via **MDM → Options → File Types** in the GUI.)*

### 3. Restart Mister Download Manager

Launch MDM detached in the background (matching its native-messaging host startup flag `/fromhost`):

```bash
systemd-run --user ~/.local/bin/MisterDownloadManager-0.5.2-linux-x86_64.AppImage /fromhost
```

## Verification

1. Confirm MDM is running and serving its local IPC socket:

```bash
pgrep -af MisterDownloadManager
cat ~/.local/share/misterdownloadmanager/ipc.json
```

2. Confirm none of the removed extensions remain in `settings.auto_types`:

```bash
grep -o '"auto_types": "[^"]*"' ~/.local/share/misterdownloadmanager/downloads.json | grep -iE '\b(PDF|MP4|MP3|WEBM|OGG)\b' || echo "OK: excluded"
```

3. Open a direct `.pdf` link in both Chromium-based and Firefox-based browsers: it should open in the browser's built-in PDF viewer instead of being auto-downloaded by MDM.
4. To manually download any of these files with MDM when desired, use **Right-click → Download with Mister Download Manager** or **Add URL** inside MDM.

## Files Modified

- `~/.local/share/misterdownloadmanager/downloads.json` — removed browser-previewable document, audio, and video extensions from `settings.auto_types` and kept `settings.capture_opened` as `false`
