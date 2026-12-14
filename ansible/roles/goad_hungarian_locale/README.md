# goad_hungarian_locale

Sets the Budapest timezone and a Hungarian keyboard layout on GOAD range machines,
on both Windows and Debian-based Linux, and enables network time sync.

By default it does **not** change the Windows display language, culture or system locale,
so Windows menus and event log messages stay in English.

- **Version:** 1.1.5
- **Platforms:** Windows, Debian-based Linux
- **Minimum Ansible version:** 2.14
- **Collections:** `ansible.windows`, `community.general`

## What it does

### Windows

1. Sets the timezone to `Central Europe Standard Time`.
2. Sets the Hungarian keyboard (`0000040e`) as the first keyboard in the registry for:
   - the user Ansible connects as (`HKCU\Keyboard Layout\Preload`)
   - the sign-in screen (`HKU\.DEFAULT\Keyboard Layout\Preload`)
3. Sets the Windows Time service (W32Time) to start automatically, starts it, and attempts a resync.
4. Reboots, but only if `goad_restart_after_locale_change` is `true` and something changed.

It does not change the keyboard of other domain users who have already signed in.

### Linux

1. Sets the timezone to `Europe/Budapest`.
2. On Debian-family systems, installs `keyboard-configuration` and `console-setup`.
3. Writes the keyboard layout to:
   - `/etc/default/keyboard` (console)
   - `/etc/X11/xorg.conf.d/00-goad-hungarian-keyboard.conf` (X11)
   - `/etc/X11/Xsession.d/90goad-hungarian-keyboard` (runs `setxkbmap` for new X sessions)
4. Runs `setupcon` and `timedatectl set-ntp true`. Failures of these two commands are ignored.
5. Reboots, but only if `goad_restart_after_locale_change` is `true` and the keyboard files changed.

## Variables

| Variable | Default | Description |
|---|---|---|
| `goad_timezone_linux` | `Europe/Budapest` | Linux timezone. |
| `goad_timezone_windows` | `Central Europe Standard Time` | Windows timezone. |
| `goad_keyboard_layout_linux` | `hu` | XKB layout on Linux. |
| `goad_keyboard_model_linux` | `pc105` | XKB model on Linux. |
| `goad_windows_apply_locale_changes` | `false` | Also change the Windows language, culture, region and system locale. See below. |
| `goad_windows_language_tag` | `hu-HU` | Language list and culture. Only used when locale changes are on. |
| `goad_windows_geo_id` | `109` | Windows region (109 = Hungary). Only used when locale changes are on. |
| `goad_windows_locale` | `hu-HU` | Format and system locale. Only used when locale changes are on. |
| `goad_restart_after_locale_change` | `false` | Reboot when the role made changes. |

## Full Hungarian regional settings on Windows (opt-in)

To switch Windows to Hungarian region, culture, language list and system locale as well:

```yaml
role_vars:
  goad_windows_apply_locale_changes: true
  goad_restart_after_locale_change: true
```

This can change the language of the Windows UI and of event log messages.
Try it on a disposable VM first.

## Example

```yaml
roles:
  - goad_hungarian_locale
role_vars:
  goad_restart_after_locale_change: false
```

## Verifying on Windows

Run these in PowerShell before and after the role:

```powershell
Get-TimeZone
Get-ItemProperty 'HKCU:\Keyboard Layout\Preload'
Get-ItemProperty 'Registry::HKEY_USERS\.DEFAULT\Keyboard Layout\Preload'
Get-UICulture; Get-Culture; Get-WinSystemLocale; Get-WinUserLanguageList
```

With the default settings, the timezone and keyboard should change, and the language,
culture and locale values should stay the same.

## License

MIT