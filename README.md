# Useful Scripts

A personal toolbox of small bash and python scripts for linux, installed
with [GNU Stow](https://www.gnu.org/software/stow/).

## Install

```sh
git clone <this-repo> ~/programming/scripts
cd ~/programming/scripts
./stow-scripts        # home/ -> ~, bash/ + python/ -> ~/.local/bin
fetch-realesrgan      # optional: Real-ESRGAN binary + models (see below)
```

`stow-scripts` can be run from anywhere and uses `--restow`, so re-running
it after renaming or deleting a script cleans up stale links.

Some scripts need `~/.env` to contain:

```sh
export GEMINI_API_KEY="..."
```

(see `home/.env.example`; `~/.env` itself is gitignored and never stowed
from the example).

## Scripts

| Script | What it does | Needs |
| --- | --- | --- |
| `calibre` | Launch Calibre (logs to `~/.local/state/calibre.log`), or `--update` via the official installer | Calibre in `~/Applications`, `wget` |
| `screenshot` | `area`/`full`/`copy`/`save-copy` screenshots to `~/Pictures/Screenshots` | Wayland: `grim`, `slurp`, `wl-copy`. X11: `maim`, `xclip`. Both: `notify-send` |
| `check-crc` | Verify CRC32 values embedded in filenames (`[5E35C32D]`) | `rhash` |
| `create-backup` | `borg create` of `$HOME` to the external disk (`BACKUP_REPO` env overrides the path) | `borg` |
| `darken-image` | Darken an image by a percentage | ImageMagick (`magick`) |
| `export-packages` | Dump native/foreign pacman package lists to a dated file (`./export-packages [dir]`) | `pacman` (Arch) |
| `file-stats` | Size statistics (mean/median/min/max/stddev) for files | coreutils (`stat`, `numfmt`) |
| `flat-mouse` | Disable mouse acceleration via `xinput` (X11 only) | `xinput` |
| `gemini` | Ask Gemini (`gemini-3.8-flash`), save numbered `gemini_response_NN.md` files (or `--no-save`) | `uv`, `GEMINI_API_KEY` |
| `image-resizer` | Resize/crop images to exact `WxH` (`-d 1920x1080`) | ImageMagick (`magick`) |
| `image-upscaler` | 4x upscale via Real-ESRGAN ncnn-vulkan (`-m anime\|real`, `-s` downscale after) | `fetch-realesrgan` ran, Vulkan GPU, `magick` for `-s` |
| `fetch-realesrgan` | Download the pinned upstream Real-ESRGAN prebuilt into `~/.local/opt/realesrgan` and SHA256-verify it | `curl` or `wget`, `unzip` or `python3` |
| `qtile-keybinds` | Print qtile keybindings as a sorted table | `qtile`, `perl` |
| `random-wallpaper` | Set a random wallpaper from a directory (default `~/Pictures/walls`) | `gsettings` (GNOME), `python3` |
| `rename-file` | Rename files to the first 16 chars of their SHA256 + extension | coreutils (`sha256sum`) |
| `screen-record` | Screen recording to `~/Videos/Recordings` (extra flags like `-g`/`-o` passed through; Ctrl+C to stop) | `wf-recorder` (wlroots Wayland) |
| `update-cli-tools` | Update CLI tools installed outside pacman (`--check` for dry run) | `uv`, `bun`, `rustup`, `cargo`, `browse`, `pi`, `cua-driver` (each optional) |
| `wallpaper` | Set background/lockscreen image, optional lutgen theme (`-l [theme]`) | `betterlockscreen`, `lutgen` only with `-l` |
| `yt-thumbnail` | Download a YouTube video thumbnail to `~/Downloads` | `uv` (`requests` via inline deps) |

## Notes

- **Real-ESRGAN**: the binary and models are not stored in this repo.
  `fetch-realesrgan` downloads the pinned upstream prebuilt
  (`xinntao/Real-ESRGAN` v0.2.5.0, the last prebuilt release) into
  `~/.local/opt/realesrgan` — override with `REALESRGAN_HOME` — verifies
  SHA256 hashes, and keeps only the `x4plus` and `x4plus-anime` models
  that `image-upscaler` uses.
- **`links/`**: personal absolute symlinks to script files in my other
  local projects (`music`, `anime-finder`). They are not stowed and will
  not resolve on another machine without adjusting the targets.
- **`home/`**: stowed to `~`. Contains `.env.example` (skipped by stow
  via `.stow-local-ignore`) — copy it to `~/.env` and fill in your key.
