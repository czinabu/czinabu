# Hi, I'm Caleb 👋

I build AI-powered web apps and games, mostly with JavaScript/TypeScript, Claude and local LLMs. My tools come from my own work in sales: I build what I wished I had on the phones. I also ran social media for a local restaurant for a year.

🌐 [calebzinabu.vercel.app](https://calebzinabu.vercel.app/) · 💼 [LinkedIn](https://www.linkedin.com/in/calebzinabu/) · 📫 czinabu@gmail.com · Wichita, KS · Open to freelance work

---

## 🎮 Now building: [Verge](https://github.com/czinabu/verge)

A full-loot PvPvE war game I'm building in **Godot 4** for Windows and Linux. Drop into hand-built worlds that never stop fighting, loot what you can, and bank it before you die. Die and everything you carried stays behind.

- **Six worlds and a shared plaza:** an open battlefield where two bot armies fight, co-op valleys, a desert salvaged by vehicle, and a sky fight over lava
- **Movement and combat:** jetpacks, thruster boots and glide wings, five summonable vehicles, and directional melee with blocks and parries
- **Multiplayer:** an authoritative dedicated server decides every hit, death and pickup and owns each player's stash, and it ships in Docker for self-hosting
- **Shipping:** a Windows installer and a Linux build that update themselves from GitHub Releases, plus Steam export presets and an upload workflow
- **Quality:** 200+ headless test suites in GitHub Actions on every PR

[Download the latest build](https://github.com/czinabu/verge/releases/tag/latest) · [Source](https://github.com/czinabu/verge)

## AI tools

### [Inroad](https://github.com/czinabu/inroad-outreach) · [Live](https://inroad-outreach.vercel.app/)
Outreach assistant for sales reps. It drafts LinkedIn, email and phone openers, runs a follow-up sequence, and has a live-call objection handler.
- **Stack:** Node.js, TypeScript, Claude API, with LM Studio or Ollama as a free local alternative
- **Bring your own model:** the browser calls the model directly, so the server never receives the user's API key
- **Security:** Content Security Policy, SSRF protection on the website reader, and DNS-rebinding protection when run locally
- **Quality:** API and prompt tests plus typechecking in GitHub Actions on every PR

### [Rolevisor](https://github.com/czinabu/rolevisor) · [Live](https://rolevisor.vercel.app)
Rewrites a resume for a specific job posting. It shows a match score, which skills you have and which are missing, and a list of what changed.
- **Stack:** Next.js, TypeScript, Claude API, Ollama / LM Studio

### Local AI dev tools
Self-hosted apps that run on your own machine, so the code never leaves it.
- [code-documentation-generator](https://github.com/czinabu/code-documentation-generator): writes Markdown docs for Python code (FastAPI, Ollama + Qwen)
- [local-refactor-dashboard](https://github.com/czinabu/local-refactor-dashboard): suggests cleaner, faster versions of code (Python, Ollama + Qwen)

## Browser games

I also build two browser games with Three.js and no asset files: every model and sound is generated in code. Both have online co-op and a self-updating Windows app.

| Game | Engineering highlights | Play |
| --- | --- | --- |
| [Power Trip](https://github.com/czinabu/power-trip) | Third-person action with three heroes, each with a 13-chapter campaign, plus raids, duels and a shared fourth act. Online co-op for up to four over WebRTC (PeerJS) with Cloudflare TURN relays, a Vite build that inlines everything into one HTML file, motion-capture animation, and an Electron Windows app that updates itself from GitHub Actions releases, with Playwright smoke tests | [Play](https://power-trip.vercel.app) |
| [Neon Trench](https://github.com/czinabu/neon-trench) | 6DOF flight combat with a 22-operation campaign, a walkable carrier hub and fleet battles you command from the bridge. Online co-op for up to four pilots with a TURN relay on a Vercel function, mouse, gamepad and touch controls, no build step, and a Windows app that updates itself from GitHub Actions releases | [Play](https://neon-trench.vercel.app/) |

## Tech

**Languages:** JavaScript · TypeScript · Python · GDScript · C++ · HTML/CSS
**Frameworks:** Node.js · Next.js · FastAPI · Godot 4 · Three.js · Electron
**AI:** Claude API · Claude Code · Ollama · LM Studio · Qwen · Gemma
**Infra:** Vercel · GitHub Actions · Docker · Linux · Tailscale
