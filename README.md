<h1 align="center">Digital Tally Counter</h1>
<p align="center">Simple digital tally counter with modern skeuomorphism design. Built by <a href="https://ahmadrka.com/">Ahmadrka</a> with Vue 3 (Vite).</p>

<div align="center"><a href="https://counter.ahmadrka.com/"><img src="https://img.shields.io/badge/VIEW%20LIVE%20DEMO-red?style=for-the-badge"></a> <a href="https://www.figma.com/community/file/1697307824979341120"><img src="https://img.shields.io/badge/VIEW%20FIGMA%20DESIGN-black?style=for-the-badge&logo=figma&logoColor=white"></a></div>

<details>
 <summary><b>Screenshots</b> <i>(click to view)</i></summary>
 <br>
 <span><b>Desktop View</b></span>
 <img src="public/screenshots/desktop.png" alt="Counter Desktop" />
 <br>
 <span><b>Menu Open</b></span>
 <img src="public/screenshots/desktop-menu.png" alt="Menu Open" />
 <br>
 <span><b>Dark Mode</b></span>
 <img src="public/screenshots/desktop-dark.png" alt="Dark Mode" />
 <br>
 <span><b>Mobile View</b></span>
 <img src="public/screenshots/mobile-menu.png" alt="Counter Mobile" />
</details>

## ⚒️ Tech Stack

- **Vue 3 (Vite)** -> Frontend Library

## 💡 Features

**Frontend Features:**

- Simple and intuitive User Interface (UI) with skeuomorphism design.
- Responsive both on desktop and mobile screen.
- Adaptive UI dark theme.
- Clean per-component code implementation.

**Not Yet Implemented (ToDo):**

- Not yet possible to fully customize the counter (fonts, button colors, etc.).
- The `box-shadow` on the counter still feels rigid when a custom color is applied.
- Menu still cannot be dragged on mobile.

## 🚀 Getting Started

This project using Node.js and PNPM, make sure you have installed PNPM and [Node.js](https://nodejs.org/) 24.12 or above.

```shell
# Check if you have installed Node.js
node --version

# Install PNPM using NPM (if not yet)
npx get-pnpm
```

### Project Setup

1. Clone project repository:

```shell
git clone https://github.com/ahmadrka/counter.git
cd counter
```

1. Install all dependencies:

```shell
pnpm install
```

1. Run the project.

```shell
pnpm dev
```

1. Open [http://localhost:5173/](http://localhost:5173/) and you're in set.

### Deployment

You can deploy this project on [Vercel](https://vercel.com/), [Netlify](https://www.netlify.com/), VPS, and others deployment platform.

Note

- If you have already setup up this project before, please proceed directly to **step 3**.
- This project does not require a .env file.

1. Clone project repository:

```shell
git clone https://github.com/ahmadrka/counter.git
cd counter
```

1. Install all dependencies:

```shell
pnpm install
```

1. Build the project:

```shell
pnpm build
```

1. Run built project.

```shell
pnpm preview
```
