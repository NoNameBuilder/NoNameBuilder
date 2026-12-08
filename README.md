<div align="center">

# 👋 NoNameBuilder

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=17&pause=1200&random=false&width=720&lines=I+make+old+phones+boot+new+things;Low-level+systems+%C2%B7+Android+%C2%B7+arm64;Rust+%C2%B7+Go+%C2%B7+C+%C2%B7+Python;If+it+has+a+bootloader%2C+I%27ll+poke+it" alt="Typing SVG" />

**I build low-level stuff — kernels, bootloaders, device bring-up and small tools that do one job well.**

[![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)](#)
[![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)](#)
[![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)](#)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](#)
[![arm64](https://img.shields.io/badge/arm64-1f6feb?style=for-the-badge)](#)
[![QEMU](https://img.shields.io/badge/QEMU-FF6600?style=for-the-badge)](#)

</div>

---

## 🔨 What I do

- 🛠️ **Device bring-up** — getting new systems booting on phones that were never meant to run them
- ⚙️ **Operating systems & kernels** — bootloaders, loaders, drivers, filesystems, QEMU harnesses
- 📱 **Android tinkering** — recovery trees, custom kernels, build automation
- 🧰 **Small sharp tools** — single-binary CLIs for downloading, patching and poking things

## 🚀 Featured projects

| Project | What it is |
|---------|------------|
| [**hakios**](https://github.com/NoNameBuilder/hakios) | A phone operating-system port: loader, UEFI port, drivers and APFS for Qualcomm hardware (Galaxy A71) + QEMU. No proprietary firmware included. |
| [**OneiOS**](https://github.com/NoNameBuilder/OneiOS) | Running a second OS beside One UI on a rooted Galaxy S25 — hosted on Android's kernel, switchable back with a reboot. Nothing flashed. |
| [**pa1q-baremetal**](https://github.com/NoNameBuilder/pa1q-baremetal) | Bare-metal boot experiments on the Galaxy S25: a kernel-only late-load from a running Android kernel, EL1 handoff, framebuffer. |
| [**UniXNU-a71**](https://github.com/NoNameBuilder/UniXNU-a71) | Boot parts (firmware, loader, kernel, boot image) for bringing a new system up on the Galaxy A71. |
| [**oneios-metal-build**](https://github.com/NoNameBuilder/oneios-metal-build) | CI builds of graphics + capture plug-ins for the OneiOS guest. |
| [**apkdl_rs**](https://github.com/NoNameBuilder/apkdl_rs) | APK downloader in Rust — Play Store, APKMirror, APKPure, tried in order. |

## 🧭 Where to start

1. **Want the big picture?** Start with [hakios](https://github.com/NoNameBuilder/hakios) — status tables keep "seen on a phone", "runs in QEMU" and "passes host tests" as three different claims.
2. **On a Galaxy S25?** [OneiOS](https://github.com/NoNameBuilder/OneiOS) is the no-flash hosted path; [pa1q-baremetal](https://github.com/NoNameBuilder/pa1q-baremetal) is the bare-metal one.
3. **On a Galaxy A71?** [UniXNU-a71](https://github.com/NoNameBuilder/UniXNU-a71).
4. **Just want a tool?** [apkdl_rs](https://github.com/NoNameBuilder/apkdl_rs) does one job.
5. Older repos below the pins are mostly archaeology — forks kept for reference, not the current story.

## 🧰 Smaller tools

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
