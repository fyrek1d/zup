# zup

A tiny Linux uploader for [Zipline](https://github.com/diced/zipline) v4. Press a key, drag a box, and the link is on your clipboard, ready to paste into Discord (or anywhere that auto-embeds).

- **Screenshots:** `zup` opens a region picker (Flameshot, grim+slurp on Wayland, or maim)
- **Files of any size:** `zup video.mp4`. Files over 90 MB are uploaded in 25 MB chunks through Zipline's partial-upload API, so they get past per-request limits like **Cloudflare's 100 MB cap** (Cloudflare Tunnel, proxied DNS). No server changes needed.
- Copies the link (`wl-copy` or `xclip`) and shows a desktop notification
- One bash script. Needs only `curl` and `jq`

## Install

```bash
# dependencies (Debian/Ubuntu shown)
sudo apt install curl jq file flameshot libnotify-bin wl-clipboard   # or xclip on X11

# script
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/fyrek1d/zup/main/zup -o ~/.local/bin/zup
chmod +x ~/.local/bin/zup

# point it at your Zipline
zup --setup
```

`--setup` asks for your Zipline URL and your token (Zipline → profile menu → **Settings** → **Token**). It stores them in `~/.config/zup/` with the token file readable only by you. You can also use the `ZIPLINE_URL` / `ZIPLINE_TOKEN` environment variables instead.

## Usage

```bash
zup                    # region screenshot → upload → link copied
zup clip.mp4 pic.png   # upload files, one link per line
```

Bind `zup` to a key (e.g. Print Screen) in your desktop's custom keyboard shortcuts. Use the full path (`/home/you/.local/bin/zup`) if your desktop doesn't search `~/.local/bin`.

### Tuning

| Variable | Default | Meaning |
|---|---|---|
| `ZUP_LIMIT_MB` | `90` | Files larger than this are chunked |
| `ZUP_CHUNK_MB` | `25` | Chunk size. Keep it under your proxy's request limit |

Zipline's own **max file size** setting still applies to the whole file, so raise it in Zipline if big uploads are rejected.

## Notes

- If Zipline sits behind an auth proxy (Authelia, Authentik…), let `/api/upload` and `/api/upload/partial` through. zup authenticates with your Zipline token.
- Large chunked files are assembled by Zipline in the background, so the link can take a few seconds to start working.

## License

MIT
