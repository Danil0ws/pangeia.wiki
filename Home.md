![Pangeia](logo.png)

# Pangeia

**One command to install any package on any Linux distribution.**

Pangeia detects your system's package manager and runs the right command.
`pkg install git` becomes `apt-get install -y git` on Debian,
`pacman -S --needed git` on Arch, `apk add git` on Alpine, and so on.

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/Danil0ws/pangeia/main/install.sh | bash
```

Open a new shell, then run `pkg install git` (or the Portuguese alias
`instalar git`).

## Supported managers

| Manager | Distributions |
|---|---|
| `apt` | Debian, Ubuntu, Mint, Pop!_OS |
| `dnf` / `yum` | Fedora, RHEL, CentOS, Rocky, Alma |
| `pacman` | Arch, Manjaro, EndeavourOS |
| `zypper` | openSUSE Leap, Tumbleweed |
| `apk` | Alpine |
| `xbps` | Void Linux |
| `emerge` | Gentoo |
| `rpm-ostree` | Fedora Silverblue, Kinoite, Bazzite |
| `transactional-update` | openSUSE MicroOS, Aeon |
| `nix` | NixOS and Nix users |
| `brew` | Homebrew (Linux and macOS) |

Missing from the native manager? Pangeia falls back to **Flatpak** before
giving up.

## Documentation

- [Documentation site](https://danil0ws.me/pangeia/) - English, Português, 简体中文, Русский
- README: [English](https://github.com/Danil0ws/pangeia/blob/main/README.md) · [Português](https://github.com/Danil0ws/pangeia/blob/main/README.pt-BR.md) · [简体中文](https://github.com/Danil0ws/pangeia/blob/main/README.zh-CN.md) · [Русский](https://github.com/Danil0ws/pangeia/blob/main/README.ru.md)
- [Contributing](https://github.com/Danil0ws/pangeia/blob/main/CONTRIBUTING.md) · [Changelog](https://github.com/Danil0ws/pangeia/blob/main/CHANGELOG.md) · [MIT license](https://github.com/Danil0ws/pangeia/blob/main/LICENSE)
