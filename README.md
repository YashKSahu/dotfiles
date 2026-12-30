# Dotfiles

My personal macOS configuration files for building a keyboard-driven, tiled desktop environment.

## Repo Contains

* **`.config/aerospace/`**: Configuration for window layouts, sizing constraints, workspaces, and navigation hotkeys.
* **`.config/sketchybar/`**: Shell-scripted status bar widgets tracking system vitals (CPU, RAM, GPU, Disk, Battery, Volume) and active spaces.
* **Zotero sync**: setup notes for WebDAV file sync to Google Drive via rclone (see the section below). The rclone config and launchd plist are gitignored.

---

## Zotero file sync (Google Drive via rclone WebDAV)

Zotero attachments sync through a local WebDAV server that forwards to a Google Drive folder. Library data (items, notes, tags) still syncs through the zotero.org account. Group libraries always use Zotero's own storage.

The rclone config and the launchd plist are **gitignored** because they hold secrets (Drive OAuth token, WebDAV password). On a new machine, recreate them as below.

### 1. Install rclone and authorize Drive

```bash
brew install rclone
rclone config    # n → name: gdrive → storage: drive → scope 1 → auto config (browser login)
rclone mkdir gdrive:ZoteroSync/zotero    # the "zotero" folder is required by Zotero
```

Optionally keep the config in this repo (it is gitignored):

```bash
mv ~/.config/rclone ~/organization/dotfiles/.config/rclone
ln -s ../organization/dotfiles/.config/rclone ~/.config/rclone
```

### 2. Run the WebDAV server at login (launchd)

Create `~/organization/dotfiles/launchagents/com.user.rclone-zotero-webdav.plist` (replace `YOUR_USER`, `CHOOSE_A_PASSWORD`; use the same password on every machine's Zotero):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
<key>Label</key><string>com.user.rclone-zotero-webdav</string>
<key>ProgramArguments</key><array>
<string>/opt/homebrew/bin/rclone</string><string>serve</string><string>webdav</string>
<string>gdrive:ZoteroSync</string><string>--addr</string><string>127.0.0.1:8080</string>
<string>--vfs-cache-mode</string><string>full</string>
</array>
<key>EnvironmentVariables</key><dict>
<key>RCLONE_USER</key><string>zotero</string>
<key>RCLONE_PASS</key><string>CHOOSE_A_PASSWORD</string>
</dict>
<key>RunAtLoad</key><true/>
<key>KeepAlive</key><true/>
<key>StandardErrorPath</key><string>/Users/YOUR_USER/Library/Logs/rclone-zotero-webdav.log</string>
<key>StandardOutPath</key><string>/Users/YOUR_USER/Library/Logs/rclone-zotero-webdav.log</string>
</dict></plist>
```

Then lock it down, symlink it and load it:

```bash
L=com.user.rclone-zotero-webdav
chmod 600 ~/organization/dotfiles/launchagents/$L.plist
ln -s ../../organization/dotfiles/launchagents/$L.plist ~/Library/LaunchAgents/$L.plist
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/$L.plist
```

Startup can take several seconds after login. Check with:

```bash
curl -u zotero:PASSWORD -X PROPFIND -H "Depth: 1" -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080/zotero/   # expect 207
```

Stop/start: `launchctl bootout gui/$(id -u)/$L` and the `bootstrap` command above. Logs: `~/Library/Logs/rclone-zotero-webdav.log`.

### 3. Zotero settings

Zotero → Settings (Cmd+,) → Sync:

1. Log in to the zotero.org account (Data Syncing).
2. File Syncing → "Sync attachment files in My Library using": **WebDAV**.
3. Protocol: **HTTP** (not HTTPS, otherwise `SSL_ERROR_RX_RECORD_TOO_LONG`).
4. URL: `127.0.0.1:8080` (no `/zotero`, Zotero appends it).
5. Username `zotero`, password = the one in the plist.
6. Click **Verify Server**, then sync.

### Notes

- Each computer needs its own rclone bridge (same Drive, same folder, same credentials). The server only listens on localhost, so phones/tablets cannot use it. For mobile, use Zotero's own storage instead.
- Pick one file storage backend. Zotero does not migrate attachments between backends.
- Idle cost is negligible (about 0% CPU, about 60 MB RAM).
- rclone's shared Drive client_id will be rate limited from 1 April 2027. Create your own client ID (https://rclone.org/drive/#making-your-own-client-id) and set it in `rclone config`.

---

## Credits

This setup relies on the following open-source projects and tweaks from AI agents:

* **[AeroSpace](https://github.com/nikitabobko/AeroSpace)** 
  An i3-inspired tiling window manager.  

* **[SketchyBar](https://github.com/FelixKratz/SketchyBar)** 
  A highly customizable script-driven status bar.

* claude, gemini, chatgpt
