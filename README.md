<div align="center">

# 🖥️ PixelCheck

**Monitor diagnostics and dead pixel testing**

🇬🇧 English · [🇵🇱 Polski](README.pl.md)

[![Downloads](https://img.shields.io/github/downloads/TWOJ-LOGIN/pixelcheck/total?style=for-the-badge&label=Downloads&color=2563eb&logo=github)](https://github.com/TWOJ-LOGIN/pixelcheck/releases)
[![Stars](https://img.shields.io/github/stars/TWOJ-LOGIN/pixelcheck?style=for-the-badge&label=Stars&color=f59e0b&logo=github)](https://github.com/TWOJ-LOGIN/pixelcheck/stargazers)
[![Release](https://img.shields.io/github/v/release/TWOJ-LOGIN/pixelcheck?style=for-the-badge&label=Release&color=10b981)](https://github.com/TWOJ-LOGIN/pixelcheck/releases/latest)
[![License](https://img.shields.io/badge/License-MIT-6b7280?style=for-the-badge)](LICENSE)

<a href="https://github.com/TWOJ-LOGIN/pixelcheck/releases/latest/download/PixelCheck.exe">
  <img src="https://img.shields.io/badge/⬇_DOWNLOAD_NOW-Windows_x64-2563eb?style=for-the-badge&logo=windows&logoColor=white" alt="Download now" height="48">
</a>

</div>

PixelCheck shows full-screen test patterns so you can inspect your display. **You judge the picture and record what you see.** Software cannot detect physical pixel defects on its own.

## ✨ Tests

| Test | What it checks |
|---|---|
| ⬛ **Dead pixels** | 9 solid colours, custom HEX, single pixel |
| 🌈 **Gradients** | RGB and greyscale, banding |
| 🎨 **Colour** | Colour bars, hue sweep, palettes |
| 🌓 **Contrast** | Near-black and near-white steps, checkerboard |
| 📐 **Grid** | Geometry, fine lines, diagonals |
| 🏃 **Motion** | Ghosting and blur with adjustable speed, size and direction |

Also included: diagnostic reports, JSON export, PDF via the print dialog, history with side-by-side comparison, dark and light themes, English and Polish interface.

## 🚀 Quick start

1. Download `PixelCheck.exe` with the button above.
2. Run it. No installation needed.
3. The file is unsigned. If SmartScreen appears, choose **More info → Run anyway**.

## ⌨️ Keyboard shortcuts

| Key | Action |
|---|---|
| `←` `→` | Previous / next pattern |
| `Space` | Next pattern |
| `H` or click | Show / hide the panel |
| `Esc` | Exit the test |

## 📋 Reports

After a test, rate each module, enter the number of dead and stuck pixels, add notes and save. In **History** you can open up to two reports to compare them, export JSON, print to PDF or delete entries. Data stays on your computer.

## 🛠️ Build from source

Requires Node.js 18+.

```bash
git clone https://github.com/TWOJ-LOGIN/pixelcheck.git
cd pixelcheck
npm install
npm run dev         # browser development mode
npm run desktop     # Electron window
npm run build:exe   # release/PixelCheck.exe
```

**Stack:** React, TypeScript, Vite, Tailwind CSS, Framer Motion, Lucide, Electron.

## 📄 License

[MIT](LICENSE) © Ex$twizzy
