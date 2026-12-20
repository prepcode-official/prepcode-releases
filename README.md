<div align="center">

<a href="https://prepcode.dev"><img src="assets/logo.png" width="120" alt="PrepCode logo"></a>

# PrepCode

**Watch your Python code run, step by step.**

A free desktop app for learning data structures and algorithms.

[![Latest version](https://img.shields.io/github/v/release/prepcode-official/prepcode-releases?style=flat-square&label=version&color=6B46FF)](https://github.com/prepcode-official/prepcode-releases/releases/latest)
[![Release date](https://img.shields.io/github/release-date/prepcode-official/prepcode-releases?style=flat-square&label=released&color=6B46FF)](https://github.com/prepcode-official/prepcode-releases/releases/latest)
![Windows, macOS and Linux](https://img.shields.io/badge/works%20on-Windows%20%7C%20macOS%20%7C%20Linux-1B0F40?style=flat-square)
![Free](https://img.shields.io/badge/price-free-F53272?style=flat-square)

[![Download for Windows](https://img.shields.io/badge/Download%20for-Windows-6B46FF?style=for-the-badge)](https://github.com/prepcode-official/prepcode-releases/releases/latest/download/prepcode-windows-x64-setup.exe)
[![Download for Mac](https://img.shields.io/badge/Download%20for-Mac-6B46FF?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/prepcode-official/prepcode-releases/releases/latest/download/prepcode-macos-universal.dmg)
[![Download for Linux](https://img.shields.io/badge/Download%20for-Linux-6B46FF?style=for-the-badge&logo=linux&logoColor=white)](#all-downloads)

[Website](https://prepcode.dev) · [All versions](https://github.com/prepcode-official/prepcode-releases/releases) · [Privacy](https://prepcode.dev/privacy) · [Terms](https://prepcode.dev/terms)

<img src="guide/images/workspace.jpg" width="840" alt="PrepCode in the middle of a Bubble sort run: the code, the list drawn as bars, and every variable">

</div>

## What it does

Write Python, press **Visualize**, and move through the run one step at a time. At each step you see
which line runs, what every variable holds, and a picture of your data.

- **Step forwards and backwards**, or play the run like a video, from 0.5× to 8×.
- **See your data structures:** lists, grids, dicts, sets, linked lists, trees, graphs and heaps, in 2D or 3D.
- **Follow function calls:** the call stack, and a tree of every call, which helps with recursion.
- **Measure Big-O:** how much more work your function does as its input grows.
- **Start from ready examples**, such as sorting and searching.
- **No Python to install.** Your code runs on your own computer.

<div align="center">
<img src="guide/images/tree.png" width="420" alt="A binary tree drawn by PrepCode, with its left and right links">
</div>

## All downloads

These links always give you the latest version.

| Your computer | Download |
|---|---|
| **Windows** 10 and 11 | [Installer (`.exe`)](https://github.com/prepcode-official/prepcode-releases/releases/latest/download/prepcode-windows-x64-setup.exe) or [`.msi`](https://github.com/prepcode-official/prepcode-releases/releases/latest/download/prepcode-windows-x64.msi) |
| **Mac**, Apple Silicon and Intel | [`.dmg`](https://github.com/prepcode-official/prepcode-releases/releases/latest/download/prepcode-macos-universal.dmg) |
| **Ubuntu, Debian, Linux Mint** | [`.deb`](https://github.com/prepcode-official/prepcode-releases/releases/latest/download/prepcode-linux-amd64.deb) |
| **Fedora, openSUSE** | [`.rpm`](https://github.com/prepcode-official/prepcode-releases/releases/latest/download/prepcode-linux-x86_64.rpm) |
| **Any other Linux** | [`.AppImage`](https://github.com/prepcode-official/prepcode-releases/releases/latest/download/prepcode-linux-amd64.AppImage) |

## Install

<details>
<summary><b>Windows</b></summary>

<br>

Open the downloaded `.exe` and follow the steps, then open **PrepCode** from the Start menu.

</details>

<details>
<summary><b>Mac</b></summary>

<br>

1. Open the `.dmg` and drag **PrepCode** onto **Applications**.
2. Open PrepCode. The first time, your Mac stops it, because PrepCode isn't registered with Apple yet.
3. Open **System Settings → Privacy & Security**, scroll down to **Security** and click **Open Anyway**.
   You only do this once.

If it says PrepCode "is damaged and can't be opened", paste this into **Terminal**, then open it again:

```sh
xattr -dr com.apple.quarantine /Applications/PrepCode.app
```

</details>

<details>
<summary><b>Linux</b></summary>

<br>

In a terminal, go to the folder with the download, then run the line for your file:

```sh
# Ubuntu, Debian, Linux Mint
sudo apt install ./prepcode-linux-amd64.deb

# Fedora
sudo dnf install ./prepcode-linux-x86_64.rpm

# openSUSE
sudo zypper install ./prepcode-linux-x86_64.rpm

# Any other Linux
chmod +x prepcode-linux-amd64.AppImage
./prepcode-linux-amd64.AppImage
```

</details>

## Help

Open the guide inside PrepCode, or write to [info@prepcode.dev](mailto:info@prepcode.dev).

---

<div align="center">
<sub>Made by <a href="https://meikuraledutech.in">Meikural</a>. This repository only holds the downloads; the app's code is kept elsewhere.</sub>
</div>
