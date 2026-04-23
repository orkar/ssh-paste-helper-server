# ssh-paste-helper-server

Server-side helper for clipboard paste over SSH into X11 clients (including Codex CLI).

## What it does
- Runs an X11 CLIPBOARD owner on `DISPLAY=:99`.
- On clipboard requests, fetches content from `http://localhost:12345/clipboard`.
- Supports text and PNG targets (`TARGETS`, `TIMESTAMP`, `image/png`, `UTF8_STRING`, `STRING`, `TEXT`).

This is the server half of a Mac-to-Linux clipboard bridge where the Mac exposes clipboard contents via HTTP through an SSH reverse tunnel.

## Files
- `bin/cc-clip-x11-owner`: Python X11 selection owner daemon.
- `systemd/cc-clip-x11.service`: user service unit for systemd.

## Requirements (Linux server)
- `python3`
- `python-xlib` (`python3 -m pip install --user --break-system-packages python-xlib`)
- `xvfb` user service running on `:99`
- Clipboard bridge endpoint reachable at `http://localhost:12345/clipboard`

## Install
```bash
mkdir -p ~/.local/bin ~/.config/systemd/user
install -m 0755 bin/cc-clip-x11-owner ~/.local/bin/cc-clip-x11-owner
install -m 0644 systemd/cc-clip-x11.service ~/.config/systemd/user/cc-clip-x11.service
systemctl --user daemon-reload
systemctl --user enable --now cc-clip-x11.service
```

## Verify
```bash
systemctl --user status xvfb.service --no-pager
systemctl --user status cc-clip-x11.service --no-pager
echo "$DISPLAY"   # should be :99 in codex shell
xclip -selection clipboard -t image/png -o | file -
```

## Notes
`xclip`/`xsel` shims alone are not enough for Codex CLI in this setup because Codex reads clipboard via X11 APIs directly and expects a live CLIPBOARD selection owner.

Finder file-copy caveat: if macOS clipboard contains file references (`public.file-url`) instead of raw image bytes, server-side code cannot resolve those Mac-local paths. The Mac daemon must convert copied image files into `image/png` bytes for full compatibility.
