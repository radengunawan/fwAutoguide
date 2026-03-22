# FWAuto Interactive Guide

> A beginner-friendly, interactive web guide that walks developers through the complete FWAuto setup — from installation to AI-powered log analysis — one step at a time.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/your-username/fwauto-guide)
![Next.js](https://img.shields.io/badge/Next.js-14-black?logo=next.js)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-38BDF8?logo=tailwindcss)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)
![License](https://img.shields.io/badge/license-MIT-green)

---

## What Is This?

This is an **interactive, step-by-step onboarding guide** for [FWAuto](https://fwauto.ai) — an AI-powered firmware development automation tool and ARM Official Technology Partner.

Instead of a static PDF or wall of documentation, this guide gives developers a structured learning experience: each step has its exact terminal commands, expected output, tips, warnings, and a verification check. Users mark each step complete as they go, track their overall progress, and finish with a working FWAuto setup.

**Built for:** Firmware engineers, embedded developers, and hobbyists who are new to FWAuto and want a guided onboarding rather than raw documentation.

---

## Live Demo

🔗 **[fwauto-guide.vercel.app](https://fwauto-guide.vercel.app)** ← deploy your own and paste the URL here

---

## Screenshots

> _(Add screenshots here after deploying — one of the sidebar + step view, one of the terminal code block, one of the completion banner)_

---

## Features

### For the user
- **6-step guided flow** — Install → Authenticate → Open Project → Build → Deploy → Log Analysis
- **Progress bar & step completion tracking** — mark each step done, see how far you've come
- **Windows / macOS toggle** — shows the right install command for your OS, automatically
- **Copy-to-clipboard** on every terminal command — no manual typing errors
- **Color-coded terminal blocks** — green for commands you type, gray for output, amber for file contents
- **Verification step per section** — each step ends with a command to confirm it worked
- **Tip & warning callouts** — common mistakes are flagged before you make them
- **AI Auto-Repair visualization** — shows how FWAuto's error repair pipeline works
- **Example AI log Q&A** — real examples of questions you can ask about UART output
- **Completion banner** — celebrates when all 6 steps are done, links to the FWAuto dashboard
- **Fully responsive** — sidebar nav collapses to a mobile menu on small screens

### For developers maintaining this guide
- All guide content lives in a single `STEPS` array — easy to edit, extend, or translate
- Each step is a self-contained object — add new steps without touching layout code
- Color theming per step — change one field to retheme an entire step
- No CMS or database needed — content is in the code, deploy is instant

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | [Next.js 14](https://nextjs.org) — App Router |
| Styling | [Tailwind CSS 3.4](https://tailwindcss.com) |
| UI Primitives | [Radix UI](https://radix-ui.com) |
| Animations | [Framer Motion 11](https://www.framer.com/motion/) |
| Icons | [Lucide React](https://lucide.dev) |
| Language | TypeScript 5 |
| Fonts | Syne (display) · DM Sans (body) · Space Mono (code) |
| Deployment | [Vercel](https://vercel.com) |

---

## Getting Started

### Prerequisites

- Node.js >= 18
- npm or yarn

### Local development

```bash
# 1. Clone the repo
git clone https://github.com/your-username/fwauto-guide.git
cd fwauto-guide

# 2. Install dependencies
npm install

# 3. Start the dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Deploying to Vercel

### Option 1 — Vercel CLI (fastest, ~1 minute)

```bash
npm install -g vercel
vercel
```

Follow the prompts. Your site goes live at a `.vercel.app` URL instantly.

### Option 2 — GitHub + Vercel Dashboard (recommended for teams)

1. Push this repo to GitHub
2. Go to [vercel.com/new](https://vercel.com/new) and import the repository
3. Vercel auto-detects Next.js — click **Deploy**
4. Done. Every `git push main` triggers an automatic redeploy

### Option 3 — One-click

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/your-username/fwauto-guide)

> **Note:** No environment variables required. The app is fully static — no backend, no database, no API keys.

---

## Project Structure

```
fwauto-guide/
├── app/
│   ├── globals.css      # Design tokens, fonts, animations, terminal styles
│   ├── layout.tsx       # Root layout, metadata, Open Graph tags
│   └── page.tsx         # ← Everything lives here: content, components, logic
├── next.config.js
├── tailwind.config.js   # Extended theme: fonts, colors, keyframes
├── tsconfig.json
├── vercel.json
└── package.json
```

The entire guide — all steps, all UI components, all interactions — is in `app/page.tsx`. This is intentional: it keeps the project approachable for people who want to fork and customize without navigating a complex component tree.

---

## Guide Content

The 6 steps map directly to the official FWAuto onboarding flow:

| # | Step | What it covers |
|---|---|---|
| 01 | **Install FWAuto** | One-command install for Windows (PowerShell) and macOS (curl). Full expected output shown. |
| 02 | **Connect AI Account** | Google OAuth login flow. 4-step visual breakdown. Auth status verification. |
| 03 | **Open Your Project** | `cd` into your firmware folder. Auto-detection of MCU (Renesas RA8T2), NPU (Ethos-U55), and toolchain. |
| 04 | **Build Firmware** | Plain English or `fwauto build`. AI auto-repair pipeline (up to 3 attempts). |
| 05 | **Deploy to Device** | Flash via J-Link, SSH/network, serial, or custom command. |
| 06 | **AI Log Analysis** | Ask plain English questions about UART output. Real example Q&A included. |

---

## Customizing the Content

All guide content is defined in the `STEPS` array near the top of `app/page.tsx`. Each step follows this shape:

```ts
{
  id: "install",           // unique string id
  number: "01",            // display number
  icon: Download,          // Lucide icon component
  color: "blue",           // "blue" | "purple" | "amber" | "green" | "teal"
  title: "Install FWAuto",
  subtitle: "Get the tool onto your machine in one command",
  duration: "~2 min",
  content: {
    intro: "...",          // paragraph explaining this step
    platform: true,        // show Windows/macOS toggle?
    commands: {
      all: [...],          // commands for all platforms
      windows: [...],      // OR platform-specific
      macos: [...],
    },
    output: [...],         // expected terminal output lines
    tips: [...],           // tip | warning | info callout boxes
    verify: {
      cmd: "fwauto --help",
      description: "...",
      expectedOutput: [...],
    },
    // Optional extras:
    steps: [...],          // visual substep cards (used in auth step)
    detection: {...},      // hardware detection grid (used in project step)
    autoFix: {...},        // AI pipeline visualization (used in build step)
    methods: [...],        // deploy method cards (used in deploy step)
    examples: [...],       // Q&A pairs (used in log analysis step)
  }
}
```

### Adding a new step

1. Add a new object to the `STEPS` array
2. Choose a `color` from the available palette
3. Fill in `content` with your commands, tips, and verify block
4. Done — the sidebar, progress bar, and navigation update automatically

### Changing the color theme for a step

Change the `color` field to any of: `"blue"` `"purple"` `"amber"` `"green"` `"teal"`. The step header, sidebar indicator, badge, border, and button all update automatically.

---

## Contributing

Issues and pull requests are welcome. A few things to keep in mind:

- Keep all content inside the `STEPS` array — don't scatter content across components
- Test on both mobile and desktop before submitting a PR
- If you add a new `content` field type, add the matching renderer inside `StepContent` in `page.tsx`

---

## License

MIT — free to use, fork, and adapt.

---

## About FWAuto

[FWAuto](https://fwauto.ai) is an AI-powered firmware development automation platform and official ARM Technology Partner. It handles firmware building, deployment, and log analysis so engineers can focus on writing firmware logic rather than managing toolchains and deciphering compiler errors.

This guide is an unofficial companion resource built to make FWAuto onboarding faster and friendlier for new users.
