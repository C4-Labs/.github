<div align="center">

[![pt](https://img.shields.io/badge/-🇧🇷_Português-0b1220?style=for-the-badge)](https://github.com/C4-Labs/.github/blob/main/profile/README.md) [![en](https://img.shields.io/badge/-🇺🇸_English-3dff9a?style=for-the-badge)](https://github.com/C4-Labs/.github/blob/main/profile/README.en.md) [![es](https://img.shields.io/badge/-🇪🇸_Español-0b1220?style=for-the-badge)](https://github.com/C4-Labs/.github/blob/main/profile/README.es.md)

<img src="https://raw.githubusercontent.com/C4-Labs/.github/main/profile/assets/banner.en.svg" alt="C4 Labs: open tools that turn old Android phones into servers" width="100%">

<br>

[![headless-lab](https://img.shields.io/github/v/release/C4-Labs/headless-lab?style=for-the-badge&label=headless-lab&color=3dff9a&labelColor=0b1220&logo=android&logoColor=3dff9a)](https://github.com/C4-Labs/headless-lab/releases/latest)
[![Documentation](https://img.shields.io/badge/docs-c4labs.fefeh.fun-f472b6?style=for-the-badge&logo=materialformkdocs&logoColor=white&labelColor=0b1220)](https://c4labs.fefeh.fun)
[![MIT license](https://img.shields.io/github/license/C4-Labs/headless-lab?style=for-the-badge&color=8b98a5&labelColor=0b1220)](https://github.com/C4-Labs/headless-lab/blob/master/LICENSE)

</div>

<img src="https://raw.githubusercontent.com/C4-Labs/.github/main/profile/assets/divider.svg" alt="" width="100%" height="6">

Open tools that turn **old Android phones into headless servers**: Termux, root (Magisk or KernelSU), little RAM and a lot of care about what can go wrong.

The phone sitting in your drawer still has a CPU, RAM, Wi-Fi and a battery that doubles as a UPS. You only need to get the interface out of the way, **without fear of bricking it**.

## 🧪 Projects

### [headless-lab](https://github.com/C4-Labs/headless-lab)

Apps, ZRAM/swap, battery, touch and screen for the daily life of a server inside a phone. **11 tools**, docs in Portuguese, English and Spanish, MIT license.

<div align="center">

<img src="https://raw.githubusercontent.com/C4-Labs/.github/main/profile/assets/terminal.en.svg" alt="Termux · Galaxy A03 Core" width="640">

<sub>Real output from the Galaxy A03 Core, trimmed to fit.</sub>

</div>

- `appctl`: app center with a risk level on every item, critical packages locked, backup and `--restore`
- `createswap`: swap and ZRAM with an on-screen plan, RAM guard, rollback and restore at boot
- `battery`: full battery report, with temperature from several sources
- `touch-ctl`, `screen-state` and `screen-toggle`: touch and screen under control, script friendly
- `labpulse`: Discord telemetry, alerts and a local web panel
- `hl-diag` and `hl-env`: privacy-filtered report and device detection
- `user-list` and `fk-ctl`: Android users and Termux identity

```bash
git clone https://github.com/C4-Labs/headless-lab.git
cd headless-lab && ./install.sh
```

### 📱 Tested devices

| Device | Android | Root |
|---|---|---|
| Galaxy A03 Core | 13 Go | Magisk |
| Redmi Note 12 4G | 13 · MIUI 14 | KernelSU |
| Galaxy J7 Prime | 8.1 · Havoc OS | Magisk |

The next version is in **beta** on `master`: see the [changelog](https://github.com/C4-Labs/headless-lab/blob/master/CHANGELOG.md) (Portuguese).

### C4 Panel Center

<div align="center">

<img src="https://raw.githubusercontent.com/C4-Labs/.github/main/profile/assets/c4-panel-center.en.svg" alt="C4 Panel Center 4.0.0 beta" width="560">

</div>

First 4.0.0 beta releases coming soon.

## 🛡️ Principles

1. **Show before touching.** The plan is printed first, with `--dry-run` and confirmation.
2. **Always leave a way back.** Backup, undo and automatic rollback.
3. **Never block the boot.** The boot hook waits for the system and always ends with `exit 0`.

## 🤝 Contribute

Got an old rooted Android? Run `hl-diag` and open a **[device report](https://github.com/C4-Labs/headless-lab/issues/new/choose)**. You can also [open an issue](https://github.com/C4-Labs/headless-lab/issues), improve the [docs](https://c4labs.fefeh.fun) or leave a ⭐.

## 👥 Who we are

- **[Renato](https://github.com/Renato-dev1)**: creator and maintainer of headless-lab.
- **Fefeh**: documentation and website.

<img src="https://raw.githubusercontent.com/C4-Labs/.github/main/profile/assets/divider.svg" alt="" width="100%" height="6">
