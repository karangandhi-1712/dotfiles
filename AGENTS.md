# AGENTS.md

Operating notes for any AI agent working in this repository.

This is a **bare-repo dotfiles setup**. `$HOME` is the work tree. Read this whole
file before editing anything; several conventions here are non-obvious and
breaking them silently damages a working desktop.

---

## 1. The git layout is unusual

`.git` is **not** at `$HOME/.git`. It is `~/.dotfiles`, and it is a *bare* repo
(`core.bare = true`) with `$HOME` added as an external work tree.

Every git command needs both:

```bash
git --git-dir="$HOME/.dotfiles" --work-tree="$HOME" <cmd>
```

`$HOME/.bashrc` defines `alias cfg` for exactly this. Do not assume plain `git`
works. Do not `cd ~/.dotfiles` and run git there — that directory *is* the git
directory, not a checkout.

`status.showUntrackedFiles` is `no` by default. To see everything:

```bash
git --git-dir="$HOME/.dotfiles" --work-tree="$HOME" -c status.showUntrackedFiles=all status
```

### Adding files

Files are added **explicitly**, never by wildcard. `~/.dotfiles/info/exclude`
is a safety net for secrets and caches, but it is not a guarantee — verify what
you staged with `git diff --cached --name-only` before committing.

---

## 2. Never commit secrets

`.bashrc` previously contained a live `COMMAND_CODE_API_KEY` export. It was
removed before commit, but the near-miss is the reason this section exists.

Before every commit:

```bash
git --git-dir="$HOME/.dotfiles" --work-tree="$HOME" diff --cached
```

Look for `KEY=`, `TOKEN=`, `PASSWORD=`, `SECRET=`, `_API_KEY`, anything ending
in a long base64-ish string. If in doubt, ask the user; do not "clean it up
later" in a follow-up commit, because git history is permanent and the remote is
**public**.

---

## 3. Commands that need sudo

Non-interactive `sudo` fails here. Two paths work:

- `pkexec <cmd>` — uses the polkit agent and may be already authorised, so it can
  run without a visible prompt. Use it for system package and flatpak operations.
- Ask the user to run a pasted block in their own terminal.

**Always show a dry run first** for destructive apt operations:

```bash
pkexec env DEBIAN_FRONTEND=noninteractive apt-get -s remove -y <pkgs>
```

Read the `The following packages will be REMOVED:` list and confirm nothing
outside the intended set is being pulled. Only then drop `-s`.

Never run `apt-get autoremove` or `flatpak uninstall --unused` without first
listing what it would take.

---

## 4. Changing GNOME settings — the two-source rule

GNOME state lives in **two places** that must both be updated:

1. **dconf** — what the running session uses. Change with `gsettings set …`.
2. **`~/.config/gtk-3.0/settings.ini` and `~/.config/gtk-4.0/settings.ini`** —
   what sandboxed and non-portal GTK apps read.

If you only set dconf, apps like VS Code (deb) and Flatpak apps keep the old
look. Both files must carry `gtk-theme-name`, `gtk-icon-theme-name`,
`gtk-font-name`, `gtk-cursor-theme-name`, and
`gtk-application-prefer-dark-theme=1`.

After any deliberate change, refresh the snapshot:

```bash
dconf dump / > ~/.config/gnome/dconf.dconf
```

Then commit that file **with** the change that caused it.

### Keys that must agree

- `org.gnome.desktop.interface gtk-theme` == `org.gnome.desktop.wm.preferences theme`
- `icon-theme` must name a theme whose `index.theme` actually exists
- `monospace-font-name` must resolve — check with `fc-match monospace`

### Wallpaper drift

`picture-uri` has been observed reverting to the previous wallpaper some minutes
after being set, with no dconf system database, cron entry, or timer to explain
it. If you change the wallpaper, re-assert it immediately before dumping dconf,
and verify it survived:

```bash
grep -A4 '^\[org/gnome/desktop/background\]' ~/.config/gnome/dconf.dconf
```

---

## 5. GTK 4 / libadwaita

`~/.config/gtk-4.0/gtk.css` and `gtk-dark.css` are symlinks to `gtk-Dark.css`.
WhiteSur's CSS uses **relative asset paths** and contains **zero** `resource://`
URIs.

`~/.config/gtk-4.0/gtk.gresource` is **deliberately absent**. It used to be a
symlink to `/usr/share/themes/Yaru-bark-dark/gtk-4.0/gtk.gresource`, which leaked
Yaru widget assets into libadwaita apps. Do not recreate it. Do not "fix" its
absence.

`gtk-application-prefer-dark-theme` must be `1`. It was previously `0` while
`color-scheme` was `prefer-dark`, which made libadwaita apps render light
controls in dark windows.

---

## 6. Fonts

Resolution is controlled by `~/.config/fontconfig/fonts.conf`, which prefers
SF Mono for `monospace` and SF Pro Display for `sans-serif`.

Any font family referenced there must either be installed or fall through
cleanly. SF Pro and SF Mono are tracked. Menlo, SF UI, Helvetica Neue,
Avenir Next, SF Compact, and PingFang are **not** tracked as a library — the
config tolerates their absence.

After touching fonts:

```bash
fc-cache -f ~/.local/share/fonts
fc-match monospace
fc-match sans-serif
```

A "font is installed but nothing uses it" bug is almost always a missing
`fc-cache` run or a name mismatch (`SF Mono` vs `SFMono`).

---

## 7. Sound theme

Theme `bigsur`, at `~/.local/share/sounds/bigsur`. It must cover every
freedesktop event name, or GNOME silently falls back.

```bash
comm -23 <(ls /usr/share/sounds/freedesktop/stereo | sort) \
         <(ls ~/.local/share/sounds/bigsur/stereo | sort)
```

Empty output = no gaps. Canonical aliases are **symlinks** (`desktop-logoff` →
`desktop-logout`, `complete` → `outcome-success`, etc.). Git stores them as
mode `120000`, which is correct — do not replace them with copies.

---

## 8. GNOME extensions

`org.gnome.shell enabled-extensions` may only contain names whose directory
exists in `~/.local/share/gnome-shell/extensions` or
`/usr/share/gnome-shell/extensions`.

A stale name does not throw a visible error. It produces a continuous stream of

```
clutter_actor_allocate: assertion '!isnan (real_allocation.x1) ...' failed
```

on every frame, which tanks performance and fills the journal. If you see that
assertion, dedupe the extension list first — do not chase Clutter.

Use the checker in `README.md`. When dropping a dead name, remove it from
`enabled-extensions` and delete its leftover dconf block under
`/org/gnome/shell/extensions/<name>/` (back up first with `dconf dump`).

---

## 9. Zen Browser

Flatpak. Its profile lives at
`~/.var/app/app.zen_browser.zen/.zen/<profile>/prefs.js`.

**Zen must be closed** before editing `prefs.js`, or it rewrites the file from
memory on exit and your edit vanishes. Close with `flatpak kill
app.zen_browser.zen`, then confirm no `/app/zen/zen` process remains.

Validate after editing:

```bash
node --check "<profile>/prefs.js"
```

The key that makes Zen respect the desktop is `zen.theme.use-system-colors`.
Without it, Zen ignores GNOME entirely. Font prefs live under
`font.name.*.x-western`; note `font.name.monospace` must name a real monospace
face, not `SF Pro Display`.

---

## 10. Verification before you claim success

Do not report a desktop change as done without running the checks in the
`README.md` **Verification checklist**. Specifically:

- `fc-match monospace` resolves to SF Mono
- no missing extension names
- sound coverage gap count is 0
- `clutter_actor_allocate` error count is 0
- the dconf snapshot contains what the live session contains

GNOME keeps running with stale state until you reload the shell. The safe reload
is `gnome-shell --replace` in the background, but warn the user first: it flashes
the screen and briefly restarts extensions. On some setups it can end the
session — prefer telling the user to log out and back in if stability matters.

---

## 11. Push policy

**Never push without explicit approval in the current conversation.** Committing
locally is fine. The remote is public and history is irreversible.

Do not amend or rewrite commits that already exist on `origin`.

---

## 12. Tone and scope

The user cares about disk usage and about the desktop actually matching macOS.
When they ask for a visual change:

- Check what is genuinely missing rather than trusting names that "look" set.
  Several keys here looked correct in dconf while pointing at uninstalled things.
- Prefer deleting redundant source trees once installed copies exist.
- Report real numbers (MB, event counts, package lists) rather than impressions.
