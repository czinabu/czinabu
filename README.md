# Hi, I'm Caleb 👋

I build AI-powered web apps and games, mostly with JavaScript/TypeScript, Claude and local LLMs. My tools come from my own work in sales: I build what I wished I had on the phones. I also ran social media for a local restaurant for a year.

🌐 [calebzinabu.vercel.app](https://calebzinabu.vercel.app/) · 💼 [LinkedIn](https://www.linkedin.com/in/calebzinabu/) · 📫 czinabu@gmail.com · Wichita, KS · Open to freelance work

📚 Currently studying for **AWS Certified Cloud Practitioner**, then **AWS Solutions Architect – Associate**.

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
Tailors a resume to a job posting and writes the cover letter. It scores keywords before and after like an applicant tracking system, shows which skills you have and which are missing, and lists what changed.
- **Job search:** live openings from Greenhouse, Lever and Ashby job boards plus remote job feeds, filtered by your titles and location, sent to the tailor in one click
- **Works without a model:** the keyword score, formatting and bullet checks, resume templates and application log are free
- **Stack:** Next.js, TypeScript, Claude API, Ollama / LM Studio

### D.E.N.N.I.S. · *source private for now*
A local-first personal AI assistant for Windows. It runs on local models, sizes itself to the PC's GPU and memory, benchmarks each installed model and routes every ask to the one that does it best, and steps aside when a game starts.
- **Memory:** a second brain of linked notes plus long-term semantic memory
- **Voice:** on-device speech-to-text, a wake word and spoken replies, with no GPU memory used
- **Reach:** a phone companion over Tailscale, and cloud models (Claude, Gemini, OpenAI, Grok) only with approval and a hard budget
- **Stack:** Python, FastAPI, React, TypeScript, Tauri, LM Studio / llama.cpp / Ollama

### Local AI dev tools
Self-hosted apps that run on your own machine, so the code never leaves it.
- [code-documentation-generator](https://github.com/czinabu/code-documentation-generator): writes Markdown docs for Python code (FastAPI, Ollama + Qwen)
- [local-refactor-dashboard](https://github.com/czinabu/local-refactor-dashboard): suggests cleaner, faster versions of code (Python, Ollama + Qwen)

## Browser games

I also build two browser games with Three.js. Both have online co-op for up to four and a Windows app.

| Game | Engineering highlights | Play |
| --- | --- | --- |
| [Power Trip](https://github.com/czinabu/power-trip) (free fan project) | Third-person action with three heroes, each with a 13-chapter campaign, plus raids, duels and a shared fourth act. Online co-op for up to four over WebRTC (PeerJS) with Cloudflare TURN relays, a Vite build that inlines everything into one HTML file, motion-capture animation, and an Electron Windows app that updates itself from GitHub Actions releases, with Playwright smoke tests | [Play](https://power-trip.vercel.app) |
| Neon Trench ($5 on [itch.io](https://dololegacy.itch.io/neon-trench)) | 6DOF flight combat with a 22-operation campaign, a walkable carrier hub and fleet battles you command from the bridge. Ships, the carrier and the trench are modelled in Blender and packed into the game. Online co-op for up to four pilots with a TURN relay on a Vercel function, mouse, gamepad and touch controls, no build step, and one codebase that serves a free web demo and the full Windows game | [Free demo](https://neon-trench.vercel.app/) · [Buy](https://dololegacy.itch.io/neon-trench) |

## Tech

**Languages:** JavaScript · TypeScript · Python · GDScript · C++ · HTML/CSS
**Frameworks:** Node.js · Next.js · React · FastAPI · Tauri · Godot 4 · Three.js · Electron · Blender
**AI:** Claude API · Claude Code · Ollama · LM Studio · Qwen · Gemma
**Infra:** Vercel · GitHub Actions · Docker · Linux · Tailscale · AWS (studying)
