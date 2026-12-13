# OMEN key on this laptop

The HP OMEN / Gaming Hub key sends **`XF86Launch2`** (evdev `KEY_PROG2`) from
the `HP WMI hotkeys` device. `omen-key` binds that key in GNOME.

## Current behavior

By default the key **shows the desktop** using GNOME's built-in
*Show Desktop* action. Press it again to bring the windows back.

```
$ omen-key status
Key:     XF86Launch2  (HP OMEN / Gaming Hub key)
Action:  show the desktop
Binding: GNOME built-in Show Desktop
```

## Change what it does

```bash
omen-key use show-desktop          # default: show/hide the desktop
omen-key use vscode                # alias for `code`
omen-key use 'code --new-window'   # any shell command
omen-key use /home/karan/Applications/myapp
```

Named aliases:

```bash
omen-key apps                      # list aliases
omen-key apps add myapp /home/karan/Applications/myapp
omen-key apps remove myapp
omen-key use myapp
```

`omen-key use ...` writes the choice to the config and applies it right away.

## Edit the config directly

`~/.config/omen-key/config.json`

```json
{
  "accelerator": "XF86Launch2",
  "action": "show-desktop",
  "apps": {
    "vscode": "code",
    "files": "nautilus",
    "terminal": "gnome-terminal"
  }
}
```

After editing it by hand, run:

```bash
omen-key apply
```

`accelerator` is the key name; change it only if you remap the key elsewhere.
`action` is either `show-desktop`, an alias from `apps`, or a command.

## How it works

- **show-desktop**: adds `XF86Launch2` to GNOME's
  `org.gnome.desktop.wm.keybindings show-desktop` list, so GNOME handles the
  key natively.
- **command**: removes `XF86Launch2` from that list and installs a GNOME custom
  shortcut (`custom_omen`) that runs `omen-key run`. That command reads the
  config and launches the chosen command.

This keeps one key with a native "show desktop" action and still allows any
command later, without extra daemons or root access.

## Troubleshooting

```bash
omen-key status    # what is configured
omen-key apply     # re-apply after manual edits
omen-key test      # run the configured action now (not show-desktop)
```

If the key ever stops working, first try `omen-key apply`. If GNOME's
*Show Desktop* entry was changed in Settings, `omen-key apply` restores the
OMEN key to it while preserving any other accelerators on that action.
