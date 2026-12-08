<div align="center">

# 👋 NoNameBuilder

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=17&pause=1200&random=false&width=720&lines=XNU+%2F+Darwin+on+phones+that+never+shipped+it;Galaxy+A71+(SM-A715F)+%C2%B7+Galaxy+S25+(SM-S931B+%2F+pa1q);arm64+bare-metal+%C2%B7+QEMU+harnesses+%C2%B7+Rust+%2F+Go+%2F+C" alt="Typing SVG" />

**Low-level bring-up, mostly getting Apple systems to boot on Qualcomm Android hardware — and writing down exactly how far each thing got.**

[![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)](#)
[![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)](#)
[![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)](#)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![arm64](https://img.shields.io/badge/arm64-1f6feb?style=for-the-badge)](#)
[![QEMU](https://img.shields.io/badge/QEMU-FF6600?style=for-the-badge)](#)

</div>

---

## 🚀 Featured work

| Project | What it is |
|---------|------------|
| [**hakios**](https://github.com/NoNameBuilder/hakios) | Apple's XNU kernel (Darwin 26/27) on Qualcomm phones + QEMU: loader, UEFI port, drivers and APFS. No Apple firmware, IPSWs or images included. |
| [**OneiOS**](https://github.com/NoNameBuilder/OneiOS) | iOS 27 beside One UI on a rooted Galaxy S25 (SM-S931B): source-built XNU hosted as a process on One UI's kernel, switchable back with a reboot. |
| [**pa1q-baremetal**](https://github.com/NoNameBuilder/pa1q-baremetal) | The bare-metal track for the S25: kernel-only late-load from a running Android kernel, EL1 handoff stub, ADT, framebuffer. Nothing flashed. |
| [**UniXNU-a71**](https://github.com/NoNameBuilder/UniXNU-a71) | iPadOS 17 kernel boot parts for the Galaxy A71 (SM-A715F): firmware, HakiOS loader, kernel and boot image. |
| [**oneios-metal-build**](https://github.com/NoNameBuilder/oneios-metal-build) | CI builds of OneiOS's Metal + capture plug-ins for the iPhone X (16.5) guest. |
| [**apkdl_rs**](https://github.com/NoNameBuilder/apkdl_rs) | APK downloader in Rust — Play Store, APKMirror, APKPure, tried in order. |

## 🧭 Where to start

1. **Want the big picture?** Read the status tables in [hakios](https://github.com/NoNameBuilder/hakios) — "seen on a phone", "runs in QEMU" and "passes host tests" are kept as three different claims.
2. **S25 / pa1q?** [OneiOS](https://github.com/NoNameBuilder/OneiOS) is the hosted path; [pa1q-baremetal](https://github.com/NoNameBuilder/pa1q-baremetal) is the no-flash, EL1-handoff path.
3. **A71?** [UniXNU-a71](https://github.com/NoNameBuilder/UniXNU-a71) builds on the hakios loader.
4. **Just want a tool?** [apkdl_rs](https://github.com/NoNameBuilder/apkdl_rs) does one job.
5. Older repos below the pins are mostly archaeology — forks kept for reference, not the current story.

## 🔧 Smaller tools

- [`surf-gui`](https://github.com/NoNameBuilder/surf-gui) — GUI front-end for `surf` using rofi
- [`Linux-Distro-Converter`](https://github.com/NoNameBuilder/Linux-Distro-Converter) — convert one distro into another supported one
- [`fastboot-maker`](https://github.com/NoNameBuilder/fastboot-maker) — patch `recovery.img` for dynamic-partition Samsung devices with avbtool + magiskboot

## 📊 Stats

<div align="center">

![GitHub stats](https://github-readme-stats.vercel.app/api?username=NoNameBuilder&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=NoNameBuilder&layout=compact&theme=tokyonight&hide_border=true)

</div>

---

<div align="center">
<sub>Everything here is experimental unless a repo says otherwise. Check each repo's own docs and back up your boot partition before flashing anything.</sub>
</div>
