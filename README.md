# PosLinux

> **Archived:** succeeded by [Arch-Helper](https://github.com/Kxinha/Arch-Helper), which is actively maintained. The script still works.

![PosLinux main screen](https://i.ibb.co/xtKtc278/Screenshot-20260506-193513.png)

With so many people moving from Windows to Linux, I made **PosLinux**: a starting point for users who find Linux hard to get into right after installing it.

### What can it do? ❓
- The home screen gives a quick overview of the system: **GPU** status, **kernels**, which **distro** you run and, when online, your **IPv4** and **IPv6 (fe80)** addresses.
- Switch **kernels**, install **GPU drivers**, check **Secure Boot** and **UEFI**, and install popular apps in one go: **Discord**, **Telegram**, **Google Chrome**, **Steam**, OBS, VLC and many more.

## Distro compatibility

- Written in pure bash, so it runs on any distro.
- It started as Arch-only, but since many commands are similar across distros, it now detects the distro and adapts.
- Not every distro is covered (NixOS, Void, Bedrock, FreeBSD and others are not).
- Current status per distro:

| Distro | Compatibility |
|---|---:|
| Arch Linux | ✅ 100% |
| CachyOS | ✅ 97% |
| EndeavourOS | ✅ 96% |
| Garuda Linux | ✅ 92% |
| Manjaro | ✅ 91% |
| Nobara | ✅ 91% |
| Fedora | ✅ 90% |
| Ubuntu | 🟡 87% |
| Linux Mint | 🟡 85% |
| Pop!_OS | 🟡 84% |
| Zorin OS | 🟡 84% |
| openSUSE Tumbleweed | 🟡 84% |
| Debian | 🟡 82% |
| openSUSE Leap | 🟡 81% |
| KDE neon | 🟡 80% |
| Artix Linux | 🟡 78% |
| RHEL | 🟡 73% |
| Rocky Linux | 🟡 72% |
| AlmaLinux | 🟡 72% |

## How to use ❓
**Open a terminal and run** (any distro): 🚀
```
curl -fsSL https://raw.githubusercontent.com/Kxinha/PosLinux/main/poslinux.sh | bash
```

Note: the script's menus are in Portuguese.
