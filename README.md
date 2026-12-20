# updateall

One command that updates an Arch Linux PC. It checks pacman, the AUR, Flatpak, npm, Rust and the rest at the same time, shows what is new, and installs what you pick.

![The picker, with Arch packages highlighted and its updates listed below](media/picker.png)

Each updater runs in your normal terminal. You still see pacman's package list, read PKGBUILDs in paru and type your own password.

## Install

You need Python 3.11 or newer, `python-rich`, and `pacman-contrib` for checking Arch packages without touching the system database.

```sh
sudo pacman -S --needed python-rich pacman-contrib
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/maynkudu/updateall/main/updateall -o ~/.local/bin/updateall
chmod +x ~/.local/bin/updateall
```

`~/.local/bin` has to be in your PATH. To remove updateall, delete that file.

## Use

```sh
updateall           # check, pick, install
updateall --check   # list updates and change nothing
updateall --yes     # skip the picker, install everything selected by default
```

`--yes` only skips the picker. Pacman, paru and the others still ask their own questions.

| Key | Action |
| --- | --- |
| Up, Down or K, J | Move. The list below shows versions for the highlighted row |
| Space | Select or unselect |
| A | Select or unselect everything except Caelestia and firmware |
| Enter | Install the selection |
| R | Check again |
| Q or Escape | Quit |

## What it updates

A row appears only when its tool is installed. Updates run in this order.

| Row | Checks with | Installs with |
| --- | --- | --- |
| Arch packages | `checkupdates` | `sudo pacman -Syu` |
| AUR packages | `paru -Qua` | `paru -Sua` |
| Flatpak apps | `flatpak remote-ls --updates` | `flatpak update` |
| Claude Code | npm registry | `claude update` |
| npm tools, system | `npm outdated` in `/usr` | `sudo npm install -g` |
| npm tools, yours | `npm outdated` in `~/.local` | `npm install -g` |
| Bun | npm registry | `bun upgrade` |
| Rust | `rustup check` | `rustup update` |
| Cargo tools | crates.io | `cargo install --locked` |
| uv tools | `uv tool list --outdated` | `uv tool upgrade` |
| Android SDK | `sdkmanager --list` | `sdkmanager --update` |
| Git checkouts | `git ls-remote` | `git pull --ff-only` |
| Caelestia config | `git ls-remote` | `caelestia update` |
| Firmware | `fwupdmgr get-updates` | `fwupdmgr update` |

Caelestia and firmware start unselected. The first can replace desktop config files and the second may need a restart.

A few things are skipped on purpose:

- npm packages in `/usr` that pacman owns, including npm itself
- uv tools installed from Git
- packages installed with `bun add -g`
- orphaned packages, which are yours to remove

## When something goes wrong

If the pacman step fails, updateall skips the AUR. Building AUR packages against half-updated libraries breaks them. Other failures don't stop the run. Ctrl+C stops the current updater and skips the rest.

A check that can't finish says "Could not check" and shows the reason when you highlight it. The command exits with 1 if an install failed, or if `--check` couldn't reach something.

The picker also warns you when you're on a tethered iPhone or a connection marked metered, and shows Arch news posted since your last full upgrade. Read that before you press Enter. After installing, it tells you if the running kernel was replaced or if `.pacnew` files are waiting.

![Summary after an update](media/summary.png)

The summary image uses simulated results.

## Configure

Everything works without a config file. To change something, create `~/.config/updateall/config.toml`:

```toml
# Rows to hide, by the name shown in the picker
skip = ["Firmware"]

# npm packages to leave at their current version
npm_pinned = ["shadcn", "@scope/tool"]

# Git checkouts to pull, such as shell plugins. Globs work
git_repos = ["~/.oh-my-zsh/custom/plugins/*"]
```

The Android SDK is found through `ANDROID_HOME`, then `/opt/android-sdk`, then `~/Android/Sdk`.

Colors come from [Caelestia](https://github.com/caelestia-dots/shell) when its scheme file exists, and from your terminal palette otherwise.

## License

[MIT](LICENSE)
