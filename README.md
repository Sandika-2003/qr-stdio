# QR Studio — Custom QR Code Generator

**QR Studio** is a modern, single-file, client-side web application for generating and customizing high-resolution QR codes in real time. Built with HTML5 Canvas, Vector SVG, Tailwind CSS, and Vanilla JavaScript—no build tools, no backend, and 100% privacy-friendly.

---

## ✨ Features

- **⚡ Real-Time Generation:** Instant live preview as you type or paste any URL or text, with a spacious, vertically resizable text box and character counter.
- **🎨 6 Dot Patterns:** Choose between *Classic*, *Bubble*, *Smooth*, *Sharp*, *Elegant*, and *Dots*.
- **👁️ 6 Eye Styles:** Customize the three corner finder patterns with *Classic*, *Circle*, *Bubble*, *Smooth*, *Elegant*, or *Dotted* styles.
- **🌈 Advanced Color Controls:**
  - **Solid Colors** with quick swatches and hex input.
  - **Linear & Radial Gradients** with adjustable angle and quick presets.
  - **Custom Eye Colors** (match pattern or set independent outer frame & inner dot colors).
  - **Solid or Transparent Backgrounds** (with checkerboard preview for transparency).
- **🖼️ Optional Center Logo:**
  - Upload via click or drag-and-drop (`PNG`, `JPG`, `SVG`, `WebP`).
  - Automatically switches QR Error Correction from **Level M** to **Level H (High)** to ensure reliable scanning.
  - Customize logo size (`15%–32%`), shape (*Rounded*, *Circle*, *Original*), and white background padding.
- **📐 6 Frame Styles:** *None*, *Simple Border*, *Bottom Label*, *Top Label*, *Card Badge*, and *Rounded Pill* with customizable CTA text and colors.
- **⚡ 8 Ready-Made Templates:** One-click presets (*Modern Dots*, *Classic Black*, *Ocean Gradient*, *Sunset Pink-Blue*, *Royal Purple*, *Emerald Minimal*, *Transparent Dark*, and *Scan Badge*).
- **📥 High-Resolution Exports:**
  - **PNG Export:** Crisp offscreen canvas rendering at any custom resolution from `128px` to `4096px` (quick presets for `256px`, `512px`, `1024px` default, `2048px`, and `4096px`).
  - **SVG Export:** Clean, scalable 1:1 Vector SVG output supporting patterns, gradients, frames, and embedded logos.

---

## 🚀 Getting Started

Since **QR Studio** is a self-contained single-file web app, no installation or build step is required.

### Run Locally
1. Clone or download this repository:
   ```bash
   git clone https://github.com/your-username/qr-studio.git
   cd qr-studio
   ```
2. Open `qr_code_generator.html` directly in any modern web browser (Chrome, Edge, Firefox, Safari).

### Deploy to GitHub Pages / Netlify / Vercel
1. Rename `qr_code_generator.html` to `index.html` (optional, for automatic root serving).
2. Push to your repository and enable **GitHub Pages** (or drag-and-drop the folder into Netlify).

---

## 🛠️ Tech Stack

- **HTML5 & Canvas API** — High-DPI live rendering and offscreen PNG export
- **SVG** — True vector export and custom rounded QR browser tab favicon
- **Tailwind CSS** (CDN) — Responsive glassmorphism UI
- **Vanilla JavaScript** — State management, custom geometry renderers, and file handling
- **[qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator)** (CDN) — Core QR matrix generation

---

## 📁 Project Structure

```text
qr-studio/
├── index.html   # Complete single-file web application
└── README.md                # Project documentation
```

---

## 🔒 Privacy

All QR code generation, logo processing, and image exports happen **100% locally in your browser**. No links, text, or uploaded logos are ever sent to an external server.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
