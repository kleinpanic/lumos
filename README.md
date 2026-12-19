# Lumos

[![CI](https://github.com/kleinpanic/lumos/actions/workflows/ci.yml/badge.svg)](https://github.com/kleinpanic/lumos/actions/workflows/ci.yml)

**Lumos** is a small Linux command‑line utility to query and set the brightness of an internal backlight panel (`/sys/class/backlight`). It has machine‑readable and human‑readable output, 10% step adjustments, percent or raw value setting, a brief X11 on‑screen popup, a saved default interface, and a `--setup` mode that installs a udev rule so you don't need root. External monitor control over DDC/CI is there too, but it's experimental (see [Known limitations](#known-limitations)).

---

## Features

- **Internal backlight control** via `/sys/class/backlight/*`
- **Machine‑readable** (`-m`) and **human‑readable** (`-r`) output
- **Step adjust** brightness up/down by 10% of max (`-a up|down`)
- **Set** brightness by percent, or by raw value with `-R` (`-s VALUE`)
- **On‑screen popup** via X11 after a change (suppressed with `-n`)
- **Persist default backlight interface** (`-d IFACE -P`)
- **Udev rule installation** (`-U, --setup`) to allow non‑root use
- **External monitors over DDC/CI** (`-x CONNECTOR`) — experimental
- **Profiles** (`--profile-new`, `--profile-load`) — placeholders only, they do nothing yet

## Supported platforms

Linux only. Lumos uses sysfs, `linux/i2c-dev.h`, libi2c and Xlib. It is built and smoke‑tested in CI on Ubuntu (latest GitHub runner) with both gcc and clang.

---

## Installation

### Prerequisites

- a C compiler (`gcc` or `clang`), `make`, `pkg-config`
- X11 development headers (`libx11-dev`)
- libi2c development headers (`libi2c-dev`)

On Debian/Ubuntu:

```bash
sudo apt update
sudo apt install build-essential pkg-config libx11-dev libi2c-dev
```

### Build & Install

```bash
git clone https://github.com/kleinpanic/lumos.git
cd lumos
make
sudo make install
```

This installs:

- BINARY → `/usr/local/bin/lumos`
- MANPAGE → `/usr/local/share/man/man1/lumos.1`

`PREFIX` and `DESTDIR` are honored (`make PREFIX=/usr`, `make install DESTDIR=/tmp/stage`). `sudo make uninstall` removes both files. To build with clang: `make CC=clang`.

The header install is still commented out in the Makefile — that's for future API support through other programs, so no headers are installed today.

### Permissions

Writing to `/sys/class/backlight/*/brightness` normally needs root. Instead of running lumos with `sudo` every time, run the setup once:

```bash
sudo lumos --setup
sudo usermod -aG video "$USER"   # if you're not in the video group yet; log out and back in
```

`--setup` writes `/etc/udev/rules.d/90-lumos.rules`, which makes backlight (and LED) brightness files group‑writable by `video`, reloads udev, fixes the existing files once, and prints a summary. It does nothing if a `90-lumos.rules` already exists in `/etc/udev/rules.d` or `/lib/udev/rules.d`.

Note: lumos looks for a backlight it can both read **and** write, so even `-m`/`-r` fail without write access. External monitors (`-x`) need read/write access to the matching `/dev/i2c-*` node.

---

## Usage

```console
$ lumos --help
Usage: lumos [options]
  -U, --setup                  configure udev rules for lumos (run as root)
  -m, --machine-readable       print raw brightness value
  -r, --human-readable         print brightness with raw and percent
  -a, --adjust <up|down>       step adjust by 10%
  -s, --set <value>            set brightness (percent)
  -R, --raw                    treat -s value as raw backlight number
  -n, --nodisplay              do not show X11 popup
  -d, --device <interface>     choose internal backlight interface
  -P, --persist-device         save chosen internal interface
  -x, --external <connector>   DDC/CI external monitor
  --profile-new <name>         create a new profile (skeleton)
  --profile-load <name>        load named profile (skeleton)
  -h, --help                   this help
```

With no action flag lumos prints the usage and exits 1. Percent values outside 0–100 are clamped with a warning. See `man lumos` for the full reference.

### Examples

- **Show internal brightness**
  ```bash
  lumos -r
  # Internal backlight: raw=450, max=1000, percent=45%
  ```

- **Step down without the popup** (good for keybindings and scripts)
  ```bash
  lumos -a down -n
  ```

- **Set to 70%**
  ```bash
  lumos -s 70
  ```

- **Save preferred internal interface**
  ```bash
  lumos -d intel_backlight -P -r
  ```

- **External monitor (experimental)**
  ```bash
  lumos -x HDMI-1 -r
  lumos -x HDMI-1 -s 70
  ```

---

## Configuration

`-P` saves the interface given with `-d` to:

```
$XDG_CONFIG_HOME/lumos/config   (default: ~/.config/lumos/config)
```

Later runs use it when `-d` isn't given; otherwise lumos picks the first usable interface in `/sys/class/backlight`.

---

## Known limitations

- The popup needs an X server. Without one (a TTY, or Wayland without XWayland) the change is written, then lumos prints `Cannot open display` and exits 1 — use `-n`.
- `-x` still requires a usable internal backlight, so it fails on desktops that have none.
- DDC/CI is simplified: it sends a plain SMBus write to VCP code `0x10` at address `0x37` instead of a full DDC/CI packet, so many monitors won't respond. `drm_dp_aux*` nodes are detected but can't be driven this way.
- Profiles are not implemented.

See [TODO.md](TODO.md) for planned work.

---

## Development

1. Clone the repo
2. Edit `src/` and `include/` as needed
3. `make` (CI builds with `-Wall -Wextra -Werror` under gcc and clang, so keep it warning‑free)
4. Submit pull requests or open issues!

---

## License

This project is released under the **MIT License**. See [LICENSE](LICENSE) for details.
