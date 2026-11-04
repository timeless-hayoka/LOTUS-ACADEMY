# LOTUS Academy

**A structured, hands-on learning platform for cybersecurity, systems, programming, and cognitive AI architecture.**

LOTUS Academy provides curated learning tracks, interactive labs, command references, an AI mentor, and progress tracking. It is designed for beginners through intermediate practitioners who want practical skills without gatekeeping or fluff.

The current release is a fully runnable frontend application with substantial content and local progress persistence. The long-term architecture (documented in `docs/`) targets live sandboxed terminals, persistent AI mentoring loops, and deeper integration with cognitive systems such as DRIFT.

---

## Features

- **Four learning tracks** — Red Team, Blue Team, Programmer, and Hacker paths with cheatsheets and full study guides
- **41 hands-on labs** — Ordered beginner-first with "Start Here" guidance across Linux, Windows, Python, networking, web, crypto, forensics, cloud, and reverse engineering
- **Command library** — 60+ categorized commands covering core operations, security tooling, Python, Bash, Git, Docker, and more
- **OS 101** — Structured exploration of Linux, Windows, and macOS (filesystems, key commands, mental models)
- **Coding Theology** — 24 progressive lessons from fundamentals through APIs, concurrency, testing, secure coding, and ethics
- **Cheat sheets** — Searchable reference sheets (Linux, Nmap, Python, Git, Bash, Metasploit, Wireshark, Docker) with copy-to-clipboard
- **AI Mentor** — Chat interface powered by Google Gemini (falls back to simulation mode without an API key)
- **Dashboard & progress** — Beginner’s Path, overall and per-module completion percentages, and "Continue Learning" recommendations (localStorage-based)
- **Auth ready** — Supabase integration for sign-in (works in demo mode without credentials)
- **Graceful degradation** — Network Map, GDrive assets, and external services have demo fallbacks so the app runs immediately after clone

---

## Quick Start

```bash
git clone https://github.com/timeless-hayoka/LOTUS-ACADEMY.git
cd LOTUS-ACADEMY
npm install
npm run dev
```

Open the URL shown by Vite (typically `http://localhost:5173`).

No backend or API keys are required to explore the content, labs, and progress tracking. Optional environment variables enable the live AI mentor and real authentication.

### Optional Environment Variables

Copy `.env.example` to `.env` and fill in values as needed:

```bash
cp .env.example .env
```

| Variable | Purpose |
|----------|---------|
| `VITE_GEMINI_API_KEY` | Enables the live AI Mentor (Google AI Studio / Gemini). Without it, the mentor runs in simulation mode. |
| Supabase keys (if configured in `src/lib/supabase.ts`) | Enables real authentication and potential future cloud progress sync. |

Never commit real keys.

### Production Build

```bash
npm run build
npm run preview   # optional local check of the production build
```

The `dist/` folder is ready for static hosting (Vercel, Netlify, GitHub Pages, etc.). A `vercel.json` is already present for SPA routing.

---

## Project Structure

```
src/
├── App.tsx                 # Router, navigation, dashboard
├── components/             # Feature modules (Labs, Academy tracks, Mentor, OS, etc.)
├── data/                   # Typed content: academy tracks, labs, commands, OS profiles, lessons
├── lib/                    # Progress engine, Supabase client, Gemini client
├── context/                # Global mentor context
└── services/               # Mock / demo services (e.g. GDrive assets)

docs/
├── LOTUS_ACADEMY_BLUEPRINT.md   # Target architecture (FastAPI + Docker sandboxes + xterm.js + memory layers)
├── LOTUS_TRANSFORM_SUMMARY.md   # What changed in the content & UX overhaul
└── LOTUS_DEV_SKILLS.md          # 30 practical shipping skills used during development
```

Content lives in typed TypeScript data files under `src/data/`. Adding or editing material does not require changes to UI components.

---

## Architecture Notes

**Current (v1 frontend)**  
React 19 + TypeScript + Vite + Tailwind CSS 4 + React Router. Progress is stored in `localStorage`. External services degrade gracefully.

**Target (see Blueprint)**  
Live terminal execution via xterm.js ↔ FastAPI WebSocket gateway ↔ per-user Docker Ubuntu containers, with PostgreSQL for accounts/progress, Redis for session history, and ChromaDB for concept/strength tracking. Curriculum generation follows a GROUND → TRY → EXPLAIN → REWARD interaction loop with an AI mentor ("Mondo") that can observe terminal output.

The blueprint and transform summary in `docs/` describe the intended evolution path.

---

## Deployment

### Vercel (recommended)

1. Import the repository in the Vercel dashboard.
2. Framework preset: Vite.
3. Build command: `npm run build`.
4. Output directory: `dist`.
5. Add any environment variables (e.g. `VITE_GEMINI_API_KEY`) in the project settings.

The included `vercel.json` rewrites all routes to `index.html` for client-side routing.

### Other static hosts

Any host that can serve a SPA from the `dist/` folder works. Ensure fallback routing points unknown paths to `index.html`.

---

## Related Projects

LOTUS Academy is part of a broader set of systems focused on persistent, stateful AI and practical technical education:

- [DRIFT](https://github.com/timeless-hayoka/drift) / [infj-bot](https://github.com/timeless-hayoka/infj-bot) — Cognitive middleware and persistent companion architecture (homeostasis, global workspace, embodiment, reflection cycles)
- Educational and security tooling workstreams (Mondo pedagogical loops, practice arenas)

---

## Contributing & Development Principles

Development of this repository was guided by a set of 30 practical shipping skills (see `docs/LOTUS_DEV_SKILLS.md`). Core principles include:

- Scope freezing and user-first design
- Type safety and defensive coding
- Structured, scalable content separate from presentation
- Build-first verification and graceful degradation
- Ship mentality: a running, useful app beats a perfect but incomplete one

Pull requests that keep the app building, preserve beginner accessibility, and maintain clear data/presentation separation are welcome.

---

## License

No license file is currently present. Rights remain with the repository owner. If you intend to use or contribute at scale, please open an issue to discuss licensing.

---

**Built for learners who want to move from theory to working systems.**  
Clone, run, and start with the Beginner’s Path on the dashboard.
