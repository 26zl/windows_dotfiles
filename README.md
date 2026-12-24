# windows_dotfiles

[![CI](https://github.com/26zl/windows_dotfiles/actions/workflows/ci.yml/badge.svg)](https://github.com/26zl/windows_dotfiles/actions/workflows/ci.yml)
[![PowerShell 5.1+](https://img.shields.io/badge/PowerShell-5.1%20%7C%207%2B-5391FE?logo=powershell&logoColor=white)](https://github.com/PowerShell/PowerShell)
[![Platform](https://img.shields.io/badge/platform-Windows%2011-0078D6?logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

My Windows 11 look as code: Nord dark theme, a wallpaper rendered for the monitor it lands
on, matching lock screen, transparency and accent colour, Windows Terminal and fastfetch
config. User scope only, reversible, no shell mods.

| Desktop | Lock screen |
| --- | --- |
| ![Desktop](windows/preview.jpg) | ![Lock screen](windows/preview-lockscreen.jpg) |

## Install

```powershell
git clone https://github.com/26zl/windows_dotfiles.git
cd windows_dotfiles
.\install.ps1 -WhatIf   # show every change, make none
.\install.ps1           # apply
.\install.ps1 -Status   # later: what is applied, what has drifted
```

Needs PowerShell 7 with Developer Mode, or an elevated shell, for the symlinks, and checks
that before its first change. Add `-Copy` to copy files instead. `-Skip` leaves steps out,
`-InstallTools` also runs `winget import` for the tool set. A run with nothing to change
writes nothing.
Run it from your own shell: elevating with another administrator's login would apply
everything to that account's profile, and the script warns when it sees that.
Windows PowerShell 5.1 runs no scripts under its default `Restricted` execution policy;
start it there with `powershell -ExecutionPolicy Bypass -File .\install.ps1`.

## What it does

| Step | Change | How |
| --- | --- | --- |
| Wallpaper | `desktop.png` and `lockscreen.png` at the primary display's resolution | `windows/New-Wallpaper.ps1`, generated, no downloads |
| Theme | Wallpaper, Nord accent `#5E81AC`, dark mode, black cursors, system sounds off, no screen saver | `windows/nord-dark.theme` |
| Appearance | Transparency on, accent on title bars (`-AccentOnTaskbar` for Start and taskbar) | The `HKCU` values Settings writes |
| LockScreen | Dimmed wallpaper as the lock screen picture | The API Settings uses |
| Links | Windows Terminal `settings.json`, fastfetch `config.jsonc` | Symlinks from the `$links` table in `install.ps1` |
| Tools | Windows Terminal, fastfetch | `winget/packages.json`, only with `-InstallTools` |

Files that get replaced go to `%LOCALAPPDATA%\windows_dotfiles\backup\<timestamp>` first,
with `.reg` exports of the registry keys that change (taken before the theme is applied), a
copy of the previous theme and `previous-lockscreen.txt`, the path of the lock screen picture
it replaced. `changes.txt` in the same folder lists every change the run made.

The theme sets no screen saver, like the themes that ship with Windows; Microsoft deprecated
screen savers, and a `.theme` without one turns the current one off.

To add a config file, put it in the repo and add one line to the `$links` table.
Windows Terminal writes UI changes through the symlink, so they land in the repo.

`terminal/settings.json` lists every profile Terminal has generated on this machine, not just
the portable ones. That is Terminal's rule, not mine. It records the GUID of each dynamic
profile (WSL distributions, Visual Studio shells, fragments such as `Microsoft.WSL`) in
`state.json` next to `settings.json`, and a profile it has seen before that has no entry in
`settings.json` counts as deleted and stays hidden (`DisableDeletedProfiles` in the Terminal
source). Trimming the file down to the built-in shells does not make Terminal regenerate the
rest, it makes them vanish. To drop a profile, keep its entry and set `"hidden": true`.

The list is therefore tied to this machine. Another machine shows the entries for software it
lacks as orphans with a warning icon, and Terminal has no per-machine overlay for
`settings.json`, so either live with the icons or edit the list there.

Current WSL ships its own profiles as a fragment under
`%LOCALAPPDATA%\Microsoft\Windows Terminal\Fragments\Microsoft.WSL\`, with the right icon and
`startingDirectory`, and that fragment hides Terminal's older built-in entry for the same
distro. Only a distribution installed the old way, Debian from the Store here, still goes
through the built-in `Windows.Terminal.Wsl` generator.

The `PSP.WizardTabs` theme in that file comes from the setup wizard of
[PowerShellPerfect](https://github.com/26zl/PowerShellPerfect), which edits Terminal's settings
and so writes through the symlink too. Nothing here uses it.

## Per machine

`install.local.psd1` (defaults for `Skip`, `AccentOnTaskbar`, `Copy`) and
`winget/packages.local.json` (extra packages, `winget export` format) are read when present
and ignored by git.

## Fonts

The Terminal profile asks for `Cascadia Mono NF`. Windows Terminal bundles Cascadia Mono
without the Nerd Font glyphs, and no winget source carries the NF build, so this is the one
manual step: take the zip from the
[cascadia-code releases](https://github.com/microsoft/cascadia-code/releases) (2404.23 or
later) and install `CascadiaMonoNF.ttf`. `-Status` reports whether the font is there.

## Revert

Import the `.reg` files from the oldest backup folder, open its `previous.theme`, and
replace each symlink (`settings.json`, `config.jsonc`) with its backed-up file, or delete
it if there is none. Each `.reg` file holds a whole key as it was before the run, so importing
it also undoes later changes to other values in that key; the screen saver comes back with
`control-panel-desktop.reg`. Choose the picture named in `previous-lockscreen.txt`, or
Spotlight, again under Settings > Personalization > Lock screen. After that
`%LOCALAPPDATA%\windows_dotfiles` and
`%LOCALAPPDATA%\Microsoft\Windows\Themes\nord-dark.theme` can go.

## Safety

Everything is `HKCU` or files under the user profile, applied with first-party mechanisms:
a `.theme` file, the Settings lock screen API, `winget`. No `HKLM`, no policies, nothing
injected into `explorer.exe`, no `irm | iex`.

Every Terminal profile starts elevated (`profiles.defaults.elevate` in
`terminal/settings.json`), because that is how I work. Everything launched from such a tab,
package install scripts included, runs as administrator. The installed `settings.json` is a
symlink to this repo, which any process running as you can edit without elevation: it can
change a profile's `commandline`, and that command then runs as administrator the next time
Terminal starts and you accept the UAC prompt. If that trade-off is not for you, remove the
one line and open the "PowerShell (Admin)" profile when you need administrator rights.

The one profile that does not elevate is "PowerShell (no admin)", for winget: since 1.30 it
refuses to install, upgrade or remove portable packages in the user profile from an elevated
session (`0x8A15007D`). Terminal cannot lower its rights, so picked from an elevated window,
or started by an elevated process, that profile runs elevated too. Open it from something that
is not elevated: Terminal's jump list on the taskbar, or `wt -p "PowerShell (no admin)"` in
Win+R.

The theme is applied by opening the `.theme` file. From an elevated or windowless session
Windows ignores that, so `install.ps1` then falls back to `windows/Set-Theme.ps1`, which
asks the theme engine (`IThemeManager` in `themeui.dll`, what Settings uses) directly. That
interface is undocumented, so afterwards `install.ps1` checks that the wallpaper and dark mode
really changed and warns if they did not; `-Status` reports the same as drift.

## Credits

Ideas from [Windots](https://github.com/scottmckendry/Windots),
[michael-gebis/dotfiles-windows](https://github.com/michael-gebis/dotfiles-windows),
[chezmoi](https://github.com/twpayne/chezmoi) and [dotbot](https://github.com/anishathalye/dotbot).
Colours by [Nord](https://www.nordtheme.com/) (MIT). Shell and editor configs live in
[PowerShellPerfect](https://github.com/26zl/PowerShellPerfect), [nvim](https://github.com/26zl/nvim)
and [vscode_config](https://github.com/26zl/vscode_config).

MIT license.
