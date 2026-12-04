# dotfiles — karangandhi-1712

Bare-repo dotfiles for **Ubuntu 24.04 / GNOME 46**, dressed as a Mac: WhiteSur
theme, SF Pro + SF Mono, WhiteSur icons and cursors, the `bigsur` sound theme,
and a frozen macOS wallpaper.

`$HOME` is the work tree. `.git` lives at `~/.dotfiles`. Nothing is tracked by
wildcard — files are added explicitly with `cfg add`.

---

## Manage these dotfiles

`cfg` is defined in `.bashrc`, which is itself tracked:

```
cfg status
cfg add <path>          # add a file/dir explicitly
cfg commit -m "…"
cfg push
```

Repo: `https://github.com/karangandhi-1712/dotfiles`

### Fresh machine bootstrap

```bash
git clone https://github.com/karangandhi-1712/dotfiles.git ~/.dotfiles
echo 'alias cfg="git --git-dir=\"$HOME/.dotfiles\" --work-tree=\"$HOME\""' >> ~/.bashrc
source ~/.bashrc
cfg config status.showUntrackedFiles no
cfg checkout -f main        # materialises every tracked file into $HOME
```

Then follow **Restore order** below. Until dconf is loaded, the desktop looks
stock; until fonts are installed, text falls back to DejaVu.

---

## What's inside

| Area | Path | Notes |
|---|---|---|
| Shell | `.bashrc`, `.profile`, `.gitconfig` | ROS 2 Jazzy, `colcon_cd`, nvm, Go, discrete-GPU sim aliases, HP Victus fan aliases |
| GNOME | `.config/gnome/dconf.dconf` | Full `dconf dump /`. Fonts, theme, cursor, icons, sounds, extensions, terminal profile |
| GTK 3/4 | `.config/gtk-3.0`, `.config/gtk-4.0` | `settings.ini` with real theme/font/icon/cursor keys + WhiteSur libadwaita `gtk-*.css` |
| Fonts | `.local/share/fonts` | SF Pro Display/Text (45 files, Apple licence included), SF Mono (12 weights), AvantGarde, GE Inspira, DejaVu ExtraLight |
| Fontconfig | `.config/fontconfig/fonts.conf` | Prefers SF Mono for `monospace`, SF Pro Display for `sans-serif`, PingFang for CJK, Apple-like hinting |
| Theme | `.themes/WhiteSur-Dark` | GTK2/3/4 + gnome-shell + plank + metacity. Only the active variant is tracked |
| Icons | `.local/share/icons/WhiteSur-dark` | `index.theme` only; themes are generated, see Restore |
| Cursors | `.local/share/icons/WhiteSur-cursors` | `index.theme` only; same reason |
| Sounds | `.local/share/sounds/bigsur` | 69 events, 0 gaps against freedesktop. Canonical aliases are symlinks |
| Wallpapers | `.local/share/backgrounds` | 5 files. Active is `StarrySur-Mac.jpg` |
| Terminal | `dconf.dconf` → `legacy/profiles:/:7dec…` | Pinned `SF Mono 11`, dark palette, `use-system-font=false` |
| Flatpak | `.local/share/flatpak/overrides` | User overrides: `global` + `app.zen_browser.zen` |
| ROS 2 | `.config/ros.org`, `.rviz2` | Machine config + saved RViz2 UI state |
| Dev tools | `.config/Code/User/settings.json`, `.config/htop` | VS Code user settings |
| Session | `.config/autostart`, `.config/plank`, `.config/tiling-assistant`, `.config/systemd/user` | Dock items, tiling layouts, one user unit |

1174 tracked files, ~61 MB. `.themes/WhiteSur-Dark` alone is 808 files and
`.config/gtk-4.0` another 212, because WhiteSur ships its assets rather than
referencing them at runtime.

---

## Home directory layout

XDG dirs follow the standard names and are **not** tracked (they hold personal
data). The shape is:

```
~/
├── dev/
│   ├── ros2/              # scratch ROS 2 workspaces
│   └── scripts/           # loose helper scripts (omen-key.sh lives here)
├── Documents/
│   ├── books/             # PDFs of books
│   ├── notes/
│   └── pdfs/
├── Downloads/
│   ├── archives/
│   ├── documents/
│   ├── installers/
│   └── media/
├── Pictures/
│   ├── Camera/
│   ├── Screenshots/
│   └── Wallpapers/
├── Videos/
│   ├── Camera/
│   └── Screencasts/
├── Music/
├── go/                    # GOPATH — do not move, Go expects ~/go
├── VectorInternship/      # sourced by absolute path in .bashrc
├── software-inventory/    # generated package inventories
└── Postman/
```

Two directories must stay at their paths:

- **`~/go`** is the default `GOPATH`. Moving it breaks `go install` targets.
- **`~/VectorInternship`** is sourced by absolute path in `.bashrc`:
  `source /home/karan/VectorInternship/vectorbot_in_warehouse/sim/install/setup.bash`

Empty scaffold dirs hold a `README.md` placeholder so they survive copies and
`git clean`. `~/dev/ros2` and `~/dev/scripts` are for new work; existing ROS 2
workspaces stay in `~/VectorInternship` because of the `.bashrc` source line.

---

## The macOS layer, concretely

### Fonts

```
interface / documents / titlebar : SF Pro Display 11
                                   SF Pro Display Semibold 11 (titlebar)
monospace                        : SF Mono 11
```

`~/.config/fontconfig/fonts.conf` sets the resolution order so nothing silently
lands on DejaVu:

- `monospace` → **SF Mono** → Menlo → MesloLGS NF → DejaVu Sans Mono
- `sans-serif` → **SF Pro Display** → SF Pro Text → SF UI Display → Helvetica Neue → Avenir Next
- CJK → PingFang SC
- `hintstyle=hintslight`, `rgba=rgb`, `lcdfilter=lcddefault` — Apple-ish, not Ubuntu's default

Verify any time with `fc-match monospace` and `fc-match sans-serif`.

### GNOME keys that matter

| Key | Value |
|---|---|
| `interface/monospace-font-name` | `SF Mono 11` |
| `interface/font-name` | `SF Pro Display 11` |
| `interface/document-font-name` | `SF Pro Display 11` |
| `wm.preferences/titlebar-font` | `SF Pro Display Semibold 11` |
| `interface/gtk-theme` | `WhiteSur-Dark` |
| `interface/icon-theme` | `WhiteSur-dark` |
| `interface/cursor-theme` | `WhiteSur-cursors` |
| `wm.preferences/theme` | `WhiteSur-Dark` |
| `interface/color-scheme` | `prefer-dark` |
| `sound/theme-name` | `bigsur` |

`gtk-theme` and `wm.preferences/theme` must agree, or GTK3 apps and the window
manager render differently. `settings.ini` carries the same values because
sandboxed and non-portal GTK apps read the file, not dconf.

### GTK 4 / libadwaita

`~/.config/gtk-4.0/gtk.css` and `gtk-dark.css` are symlinks to `gtk-Dark.css`.
WhiteSur's CSS references assets by **relative path** (`assets/…`,
`windows-assets/…`) and contains zero `resource://` URIs, so the
`gtk.gresource` symlink is **not** tracked. A previous setup pointed it at
`/usr/share/themes/Yaru-bark-dark/`, which leaked Yaru assets into libadwaita
widgets. Do not recreate it.

### Sounds

Theme `bigsur`, 69 events. Covers every freedesktop event plus every GNOME
canonical name. Two classes of fix are baked in:

- **Aliases** — GNOME asks for names the theme did not ship under those exact
  names. Stored as symlinks: `desktop-logoff` → `desktop-logout`, `complete` →
  `outcome-success`, `message` → `message-new-instant`, `system-ready` →
  `desktop-login`.
- **Gap fill** — the remaining freedesktop events map to the nearest Big Sur
  sound, e.g. `window-attention` → `bell`, `screen-capture` →
  `complete-media-burn`, `suspend-error` → `dialog-error-serious`.

Check coverage with:

```bash
comm -23 <(ls /usr/share/sounds/freedesktop/stereo | sort) \
         <(ls ~/.local/share/sounds/bigsur/stereo | sort)
```

Empty output means no gaps.

### Wallpaper

Active: `.local/share/backgrounds/StarrySur-Mac.jpg` (6016×3384, 8.9 MB),
set for `picture-uri`, `picture-uri-dark`, and the screensaver. Converted from
HEIC because GDM reads the lock-screen background before the session starts and
handles JPEG more reliably. `.config/background` (17 MB) is the legacy
GNOME-written copy; it is tracked but no longer referenced.

### Terminal

gnome-terminal profile `karan` (`7dec8847-…`):

```
font='SF Mono 11'   use-system-font=false   use-theme-colors=false
background='#1E1E1E'   foreground='#E6E6E6'   login-shell=true
```

The font is **pinned** on purpose. With `use-system-font=true` the terminal
follows `monospace-font-name`; pinning makes a fresh restore reproduce this
exactly even if that key later changes.

### Zen Browser

Flatpak `app.zen_browser.zen`. Its profile prefs are machine-local, not tracked,
but the values that make it match the desktop are:

```
font.name.monospace.x-western  SF Mono
font.name.sans-serif.x-western SF Pro Display
font.name.serif.x-western      SF Pro Text
font.size.monospace.x-western  13
font.size.variable.x-western   16
zen.theme.use-system-colors    true
browser.theme.toolbar-theme    1        # dark
```

Zen ignores GNOME unless `zen.theme.use-system-colors` is true. Edit
`prefs.js` only while Zen is closed, or it overwrites the file on exit.
`~/.local/share/flatpak/overrides/app.zen_browser.zen` exposes `~/.themes`
and `~/.icons` read-only and sets `GTK_THEME=WhiteSur-Dark`, which covers the
GTK parts of the window.

---

## Restore order on a fresh Ubuntu

1. **Base packages**
   ```bash
   sudo apt install sassc gtk2-engines-murrine optipng inkscape gnome-tweaks \
                    gnome-shell-extension-manager
   ```

2. **WhiteSur GTK theme**
   ```bash
   git clone --depth=1 https://github.com/vinceliuice/WhiteSur-gtk-theme.git
   cd WhiteSur-gtk-theme && ./install.sh -c dark
   ```
   The tracked `~/.config/gtk-4.0/` already carries the libadwaita CSS, so this
   mainly rebuilds `~/.themes/*` and `~/.local/share/themes/*`.

3. **WhiteSur icons and cursors**
   ```bash
   git clone --depth=1 https://github.com/vinceliuice/WhiteSur-icon-theme.git
   cd WhiteSur-icon-theme && ./install.sh -d ~/.local/share/icons -t default
   cd .. && git clone --depth=1 https://github.com/vinceliuice/WhiteSur-cursors.git
   cd WhiteSur-cursors && ./install.sh
   ```
   Only `index.theme` is tracked for these; the image trees are generated.

4. **Fonts** — the checkout brings SF Pro and SF Mono. Then:
   ```bash
   fc-cache -fv ~/.local/share/fonts
   fc-match monospace      # expect: SF Mono
   ```
   Menlo, SF UI, Helvetica Neue, Avenir Next, SF Compact and PingFang are
   **not** tracked as a library. Pull them from `supercomputra/SF-Mono-Font`
   and a macOS font set if you want the fuller stack that `fonts.conf` mentions;
   absent families fall through cleanly.

5. **dconf** — last, after themes and fonts exist:
   ```bash
   dconf load / < ~/.config/gnome/dconf.dconf
   ```
   Then log out and back in once.

6. **Flatpak**
   ```bash
   flatpak install -y flathub app.zen_browser.zen
   flatpak install -y flathub org.gtk.Gtk3theme.WhiteSur-Dark
   ```
   User overrides arrive with the checkout. For the system-level override:
   ```bash
   sudo tee /var/lib/flatpak/overrides/global >/dev/null <<'EOF'
   [Context]
   filesystems=xdg-config/gtk-3.0;xdg-config/gtk-4.0;
   EOF
   ```

---

## GNOME extensions

Enabled, and **present on disk** — 15:

```
blur-my-shell              dash2dock-lite          just-perfection
compiz-alike-magic-lamp    ding                    logomenu
compiz-windows-effect      rounded-windows         runcat
cputemp                    search-light            show-desktop-hot-corner
tiling-assistant           user-theme              Vitals
```

Disabled but installed: `MacPeek`, `hotedge`, `ubuntu-dock`.

`enabled-extensions` must only list extensions that exist in
`~/.local/share/gnome-shell/extensions` or `/usr/share/gnome-shell/extensions`.
A stale name does not fail loudly — GNOME Shell logs
`clutter_actor_allocate: assertion ... failed` on every frame instead. Check with:

```bash
python3 - <<'EOF'
import subprocess, os
out = subprocess.run(['gsettings','get','org.gnome.shell','enabled-extensions'],
                     capture_output=True, text=True).stdout
en = [x.strip().strip("'") for x in out.strip().strip('[]').split(',') if x.strip()]
inst = set()
for b in ('~/.local/share/gnome-shell/extensions',
          '/usr/share/gnome-shell/extensions'):
    b = os.path.expanduser(b)
    if os.path.isdir(b): inst |= set(os.listdir(b))
print('missing:', [e for e in en if e not in inst] or 'none')
EOF
```

---

## Verification checklist

```bash
fc-match monospace            # SF Mono
fc-match sans-serif           # SF Pro Display
gsettings get org.gnome.desktop.interface monospace-font-name
dconf read /org/gnome/terminal/legacy/profiles:/:7dec8847-4baa-4d2a-8d7f-5fe3a73bb1b3/font
comm -23 <(ls /usr/share/sounds/freedesktop/stereo | sort) \
         <(ls ~/.local/share/sounds/bigsur/stereo | sort)   # empty
journalctl --user -b | grep -c clutter_actor_allocate      # 0
```

---

## Dos and don'ts

- **Do** keep `gtk-theme` and `wm.preferences/theme` in sync.
- **Do** quit Zen before editing its `prefs.js`.
- **Do** dump dconf into `.config/gnome/dconf.dconf` after any deliberate
  desktop change, and commit it together with the change.
- **Don't** recreate `~/.config/gtk-4.0/gtk.gresource` — it is deliberate absent.
- **Don't** let `enabled-extensions` accumulate names whose extensions are gone.
- **Don't** commit secrets. `.bashrc` once carried an API key; `info/exclude`
  covers the common paths but explicit adds bypass nothing — check the diff.
