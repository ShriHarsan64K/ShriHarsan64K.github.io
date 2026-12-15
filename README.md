# 🌤️ Shri Harsan M — Portfolio

A black-and-white, terminal-flavoured portfolio: interactive particle-text hero, scroll-pinned journey, draggable 3D project carousel and an animated terminal — all in a single dependency-free HTML file.

[![Portfolio Live](https://img.shields.io/badge/Portfolio-Live-brightgreen)](https://shriharsan64k.github.io)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

**🔗 Live Site:** [https://shriharsan64k.github.io](https://shriharsan64k.github.io)

---

## ✨ Features

### 🎨 Visual Design
- **Sidebar file-explorer navigation** — VS Code-style tree (`home.jsx`, `about.md`, `projects/*.jsx`, etc.) that scrolls to and highlights each section
- **Hand-built cloud sky** — layered, irregular cumulus clouds (randomly generated from overlapping soft gradients, never the same twice) with wandering dust-mote particles and a few drifting bird doodles
- **Day/night toggle** (☀️ / 🌙 in the hero) — flips the entire site to a dark theme: sidebar, cards, text, and a moonlit sky with twinkling stars, not just the hero
- **Soft sun-glow** in the hero for a warm, sunlit feel during the day
- **Custom cursor** — a small dot with a trailing ring that expands over links, cards, and buttons
- **Subtle film-grain overlay** across the whole page for an editorial, non-flat feel

### 🛠️ Technical Features
- ✅ Fully responsive (mobile → desktop), sidebar collapses to a toggle menu on small screens
- ✅ Zero build step, zero dependencies — a single self-contained `index.html`
- ✅ AJAX contact form via FormSubmit (stays on page, inline success/error message)
- ✅ Two-row auto-scrolling skill marquee with real technology logos
- ✅ 8-project showcase: one flagship featured card + a responsive grid for the rest
- ✅ Alternating left/right experience timeline with a line that fills in as you scroll
- ✅ Tiered achievements (Wins / Finalist / Runner-up / Leadership) and a uniform certifications grid
- ✅ Downloadable résumé button, always visible in the sidebar
- ✅ Respects `prefers-reduced-motion` — animations disable gracefully

---

## 🚀 How to Update Your GitHub Pages

### **Updates will reflect at:** https://shriharsan64k.github.io

### **Method 1: GitHub Website** (Easiest)
1. Go to: https://github.com/ShriHarsan64K/ShriHarsan64K.github.io
2. Click on `index.html` → click the ✏️ pencil icon
3. Select all, delete, paste in the new version
4. Scroll down → click **Commit changes**
5. Wait 1–2 minutes → hard refresh your site (Ctrl+Shift+R / Cmd+Shift+R) since GitHub Pages caches aggressively

### **Method 2: Git Command Line**
```bash
# Clone your repo
git clone https://github.com/ShriHarsan64K/ShriHarsan64K.github.io.git
cd ShriHarsan64K.github.io

# Replace index.html (and Shri_Harsan_Resume.pdf if updating your résumé)

# Commit and push
git add .
git commit -m "Update portfolio"
git push origin main

# Wait 1-2 minutes for GitHub Pages to rebuild
```

### **Check Deployment Status:**
https://github.com/ShriHarsan64K/ShriHarsan64K.github.io/actions
✅ Green checkmark = deployed successfully.

**Important:** the résumé button in the sidebar links to `Shri_Harsan_Resume.pdf` by filename — keep that file in the repo root alongside `index.html`, and keep the filename exact if you ever replace it.

---

## 📧 Contact Form Setup

**Important:** the form only works once the site is actually hosted (won't send from a local file).

### First-Time Setup (ONE TIME):
1. Visit: https://shriharsan64k.github.io
2. Submit a test message via the contact form
3. Check your email: **shriharsang@gmail.com**
4. Click the verification link from FormSubmit
5. Done — future messages arrive directly in your inbox

**Behavior:**
- Submits via `fetch`, so the page never reloads or redirects
- Shows an inline "message sent" confirmation (or a clear error if something fails)
- Resets the form automatically after a successful send

---

## 📱 Responsive Design

| Device  | Resolution | Status |
| ------- | ---------- | ------ |
| Mobile  | 375px+     | ✅      |
| Tablet  | 768px+     | ✅      |
| Laptop  | 1366px+    | ✅      |
| Desktop | 1920px+    | ✅      |

---

## 🎨 Customization

### Change email:
Search for `shriharsang@gmail.com` — it appears in the contact form's action URL and the mailto link.

### Change colors:
Near the top of the `<style>` block, inside `:root` — e.g. `--navy`, `--purple`, `--red`, `--green`, `--cream`. There's a matching `body.night-mode { ... }` block just below it for the dark theme.

### Update content:
- **Name / tagline / stats:** inside `<header class="hero">`
- **About text:** inside `<section id="about">`
- **Experience:** inside `<section id="experience">` — each role is a `.tl-row`
- **Projects:** the `projects` array near the bottom `<script>` — edit title, description, stats, tags, and GitHub links there; the page renders itself from that array
- **Achievements / certifications:** inside their respective `<section>` blocks
- **Social links:** inside `<section id="contact">`

---

## 🛠️ Technologies
- **HTML5** + **CSS3** + **JavaScript** (vanilla, no frameworks, no build step)
- **Google Fonts** — Fraunces, Work Sans, IBM Plex Mono
- **FormSubmit** — contact form backend
- **GitHub Pages** — free hosting

---

## 📄 License
MIT License — see LICENSE file.

---

## 📞 Contact
- **Email:** shriharsang@gmail.com
- **GitHub:** [@ShriHarsan64K](https://github.com/ShriHarsan64K)
- **LinkedIn:** [shriharsan](https://linkedin.com/in/shriharsan)
- **LeetCode:** [KptbBoLr4X](https://leetcode.com/KptbBoLr4X)
- **Portfolio:** [https://shriharsan64k.github.io](https://shriharsan64k.github.io)
