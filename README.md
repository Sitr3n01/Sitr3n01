<div align="center">

<img src="assets/banner.svg" width="100%" alt="José Gilberto, full-stack developer. I build complete systems and run them in production.">

**English** · [Português](https://github.com/Sitr3n01/Sitr3n01/blob/main/README.pt-BR.md)

Brasília, Brazil · [Portfolio](https://sitr3n01.github.io/) · [zegilfarias@outlook.com](mailto:zegilfarias@outlook.com) · Discord `sakikmr`

</div>

I build and maintain software end to end, from the data model and interface to testing, deployment and operations. For a real client, I run a Django + Wagtail platform that powers two live websites and their editorial dashboard. Separately, I built Local AI, a personal stack for local models: an inference server in Go for coding agents and a Rust desktop app in front of it. The server is functional for my use case and currently marked canary rather than formally production-qualified. On Windows, I built XGB_P, a controller-first game bar for the Xbox full screen experience. I also work on multiplayer and gameplay systems for Unity team projects in the Brasília Game Hub incubation program.

## Featured projects

<p align="center">
  <a href="https://github.com/Sitr3n01/news_portal"><img src="https://raw.githubusercontent.com/Sitr3n01/news_portal/master/docs/images/social-preview.jpg" width="32%" alt="news_portal: one Django + Wagtail codebase behind two production sites and their newsroom"></a>
  <a href="https://github.com/Sitr3n01/Local_AI"><img src="https://raw.githubusercontent.com/Sitr3n01/Local_AI/main/docs/images/social-preview.png" width="32%" alt="Local AI: a loopback-only inference server and a desktop app for local models and coding agents, next to the app asking permission to run a command and the monitor's RAM card"></a>
  <a href="https://github.com/Sitr3n01/XGB_P"><img src="https://raw.githubusercontent.com/Sitr3n01/XGB_P/main/docs/images/social-preview.png" width="32%" alt="XGB_P: a controller-first game bar for the Windows 11 Xbox full screen experience, next to its Home panel with two open games and quick access"></a>
</p>

### [news_portal](https://github.com/Sitr3n01/news_portal) &nbsp; ![status: in production](https://img.shields.io/badge/status-in%20production-2ea44f)

One Django 5.2 + Wagtail 7.4 codebase behind two production websites for a real client and the newsroom panel their team uses every day. [Komuniki](https://komuniki.com.br) is the site of a communication and arts school, and [Blog da Kelly](https://kellyfarias.com.br/news/) is a news portal. I built it and operate it end to end; it has been live since June 2026.

**In numbers:** 823 tests, branch coverage enforced at 82%, 7 internal security review findings (3 high) fixed with regression tests, Docker build cache cut from 23.95 GB to 442 MB.

<details>
<summary>What's inside</summary>
<br>

- **Motion that respects the reader.** A WebGL hero in three.js with custom shaders and GSAP text reveals. All of it backs off under `prefers-reduced-motion`.
- **A newsroom the client's team uses daily.** The Django admin (Unfold) and the Wagtail admin merged into one panel, with an editorial workflow: reporters write, editors approve, and scheduling only publishes approved revisions.
- **Internal security review.** An internal review across five security categories found 7 issues (3 high), all fixed with regression tests. Nonce-based CSP, extension and MIME checks on uploads, Google sign-in, django-axes and Cloudflare Turnstile.
- **Operations on a small VPS.** Docker Compose behind Cloudflare on 1 vCPU and 4 GB. Deploys are pull-based: the server fetches an approved tag, so CI holds no server credentials. I found and fixed a deploy stuck retrying for two months and Docker images that grew quadratically with database dumps, which took the build cache from 23.95 GB to 442 MB.
- **Quality gates.** 823 tests, branch coverage enforced at 82% (83.5% today), CodeQL, pip-audit, secret scanning and a protected `master`.

**Technologies:** Python · Django · Wagtail · PostgreSQL · HTMX · Alpine.js · Tailwind CSS · three.js · GSAP · Docker · Nginx · GitHub Actions

</details>

### [Local AI](https://github.com/Sitr3n01/Local_AI) &nbsp; ![status: server canary, app 1.2.0](https://img.shields.io/badge/status-server%20canary%20%C2%B7%20app%201.2.0-orange)

A local AI stack for Windows, in one repository: a loopback-only inference server in Go that lets coding agents such as Codex, Claude Code and OpenCode run against a local model, so source code, prompts and credentials never leave the machine, and a Rust desktop app that puts chat, those agents and a consent-gated personal memory behind one window.

**In numbers:** 18.2 ms p95 edge overhead against a 50 ms gate, 12/12 long-context retention up to 1M tokens on a 16 GB card, a live round across three agent engines with no security failures, 915 Go tests and 592 Rust tests, a threat model and 29 ADRs.

<details>
<summary>What's inside</summary>
<br>

The server is an inference and admission-control plane in front of llama.cpp, plus the Windows plumbing to run it as a supervised service; the app is its Tauri 2 front end. Until December 2026 they were two repositories, `local-ai-provider` and `IA_SH_2`.

- **Security invariants enforced by tests.** Every listener is literal loopback, the client's `Authorization` header never reaches the model, there is no cloud fallback, and logs carry metadata only. An unknown route, model or encoding fails closed.
- **One window, one GPU slot.** Chat and coding agents (OpenCode, Claude Agent and Codex over the Agent Client Protocol) share one first-come, first-served inference slot. An agent opens in the permission mode you chose and fails closed if its engine lacks it, and it reads your personal memory only through an MCP bridge that asks you on every read.
- **Measured, with linked evidence.** 18.2 ms p95 edge overhead against a 50 ms gate; 12/12 planted-fact retention up to 1M tokens and 35 tok/s decode at 128k for Qwen 4 35B-A3B on a 16 GB card; a real Codex session that fixed a failing Go test in 114 s; and a live round of the app in which nothing was written without permission and no memory reached the model when the grant was denied.
- **Engineering.** 10 Go executables (edge, a supervisor with Windows Job Object containment, a browser monitor, MCP servers and tooling) and a Rust workspace (mode arbiter, server client, memory, engines and a mock LLM); 915 Go tests and subtests, 592 Rust tests, a threat model and 29 ADRs. CI runs Staticcheck, govulncheck, the race detector, clippy, Gitleaks over the full history and CodeQL; server releases ship with an SBOM and SHA-256 sums, and app releases with SHA-256 sums and a build provenance attestation.
- **Honest status.** Models move through a promotion gate, and production stays blocked until the last evidence is in. When the v1 prototype leaked a credential into local logs, I documented it in an [open incident report](https://github.com/Sitr3n01/Local_AI/blob/main/server/incident-reports/2026-07-20-panel-zstd-credential-exposure.md) and made metadata-only logging a tested invariant.

**Technologies:** Go · Rust · Tauri 2 · llama.cpp · SQLite · Model Context Protocol · Agent Client Protocol · Windows API · PowerShell · AMD ROCm · GitHub Actions · CodeQL

</details>

### [XGB_P](https://github.com/Sitr3n01/XGB_P) &nbsp; ![status: v3.0.0 candidate](https://img.shields.io/badge/status-v3.0.0%20candidate-orange)

A controller-first game bar for the Windows 11 Xbox full screen experience, built around Steam Big Picture and a DualSense. One press of PS opens it over the game, the controller drives it, and input goes back to Steam when it closes, without touching a single Microsoft binary.

**In numbers:** Steam commands land in 30–138 ms through a local channel instead of about 1.1 s through the shell, 95.9% fewer layout passes per panel transition, a 1.0 MB executable with no test code inside, 22 verification modes per candidate and 114 ADRs.

<details>
<summary>What's inside</summary>
<br>

A single resident WPF process on the .NET Framework that ships with Windows: nothing to install, no service, no driver.

- **Input and focus handed over cleanly.** The bar opens only after PS is released, moves Steam to its desktop layout through a confirmed Steam Input cycle and blocks navigation until Steam lets go of the controller. Focus goes back to the exact window it came from, and activation reads the Xbox mode from the official API and fails closed.
- **Processes acted on by identity.** Pause, resume and close re-check the PID and creation time, a journal written before each pause resumes games after a crash, and switching games waits for Steam to end the session so its overlay never sticks.
- **One bar for the whole PC.** Open games, quick access and media on Home; program search typed on a controller keyboard; per-app audio, AMD ReLive capture and ADLX graphics settings; HWiNFO and RTSS sensors, where missing data shows as unavailable rather than a made-up number. Logitech G HUB battery, Samsung TV control and PS wake are optional and stay off or read-only until set up.
- **Invariants in the gate.** The DualSense is read-only, injection APIs such as `WriteProcessMemory` are rejected in the source, and nothing is installed: no package, certificate, service or scheduled task.
- **Engineering.** About 26.9k lines of C# 5 plus 10k lines of verification suites that compile only into a separate test build. Every verification run writes a receipt bound to the executable's SHA-256, and the gate refuses stale or tampered ones. CI runs the static checks, both builds and the fixture suites; Gitleaks covers the full history, CodeQL and Dependabot are on, and the release workflow attaches build provenance.
- **Honest status.** Implemented, passing the local gate and CI, and in daily use on my machine. Physical validation in the Xbox mode (Steam, DSX, real games, the TV) is still pending, so no release has been published yet.

**Technologies:** C# · WPF · .NET Framework 4.8 · Windows API · Steam · DualSense (HID) · AMD ADLX · HWiNFO · RTSS · GitHub Actions · CodeQL

</details>

## Game development

Unity 6 team projects developed in the Brasília Game Hub incubation program (June–December 2026).

### [ExoBeast](https://github.com/Matt040205/ExoBeast) &nbsp; ![status: in development](https://img.shields.io/badge/status-in%20development-orange)

Co-op tower defense for 1–4 players online, incubated at Brasília Game Hub. I own the multiplayer end to end (about 9.1k lines of C#): Epic Online Services login and lobbies, Unity Relay and the Netcode for GameObjects session flow.

<details>
<summary>More</summary>
<br>

The host is the authority for gameplay state. I also did the network optimizations, an eight-sprint refactor of the lobby under a ratchet quality gate, the FMOD integration, two editor tools (Exo Config and a Blender-to-Unity bridge) and about 140 NUnit tests.

</details>

### [Loopia](https://github.com/Matt040205/Loopia) &nbsp; ![status: prototype](https://img.shields.io/badge/status-prototype-orange)

A loop-based strategy prototype: the hero runs a procedurally generated hex ring on his own while the player shapes the world with island cards. I wrote all the gameplay code of the current version (about 5.6k lines of C#); credits are in its [README](https://github.com/Matt040205/Loopia#team).

<details>
<summary>More</summary>
<br>

In `Assets/Scripts/Hex`: a ring generator that keeps a valid cycle as it gets irregular, a NavMesh baked at runtime with jump links between islands, data-driven cards that simulate a full lap before accepting a placement, auto-combat, enemy AI and a JSON save.

</details>

## Other projects

- **[Quality Review](https://github.com/Sitr3n01/quality_review):** a deterministic CI/CD quality gate for AI-assisted codebases, with skills for Claude Code and Codex. Baseline ratchets let metrics improve and block regressions; AI only explains the verdict. The same approach guided the ExoBeast lobby refactor.
- **[LUMINA](https://github.com/Sitr3n01/lumina):** a local-first Windows desktop app for short-term rental hosts, with iCal sync across Airbnb and Booking.com, conflict detection, documents and notifications. Electron, React and FastAPI; Alpha release.

## How I work

My approach starts with understanding the problem, its goals and the difficulties involved. I like to explore different paths before settling on a solution, combining technical research, agentic AI tools and hands-on experimentation.

I'm constantly curious about hardware, software and new technologies, which drives me to explore different tools, methodologies and possibilities. Along the way, I try to understand not only how each solution works, but also its strengths, limitations and impact on performance, complexity and maintainability.

Building on that investigation, I plan an architecture that fits the project's needs and develop the solution incrementally, using tests and deterministic checks to validate each step. My goal is to build well-grounded solutions, with quality code and results that match what was planned.

## Stack

**Core:** Python, Django, Wagtail, FastAPI, Go, PostgreSQL, HTMX, React, Docker Compose, GitHub Actions, Unity 6 and C#.

<details>
<summary>Full stack by area</summary>
<br>

| Area          | Technologies                                                                                                                   |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Back end**  | Python, Django, Wagtail, FastAPI, SQLAlchemy, Pydantic, Go, REST APIs                                                          |
| **Front end** | HTMX, Alpine.js, Tailwind CSS, three.js (WebGL), GSAP, React, Vite, TypeScript, JavaScript                                     |
| **Data**      | PostgreSQL, SQLite                                                                                                             |
| **DevOps**    | Docker Compose, Nginx, Gunicorn, Cloudflare, Sentry, Let's Encrypt, Linux VPS, GitHub Actions, Git                             |
| **Quality**   | pytest, Ruff, ESLint, Staticcheck, govulncheck, CodeQL, Gitleaks, SBOM, quality gates                                          |
| **Security**  | Threat modeling, CSP, OAuth, credential management, ACL and firewall hardening, least privilege                                |
| **Systems**   | Windows API (Job Objects, Credential Manager, ACLs, named pipes), PowerShell, process supervision                              |
| **AI**        | Local inference (llama.cpp), OpenAI-compatible APIs, Model Context Protocol, Agent Client Protocol, LLM APIs, AI coding agents |
| **Games**     | Unity 6, C#, Netcode for GameObjects, Epic Online Services, Unity Relay, FMOD, NUnit, Blender add-on development (Python)      |
| **Desktop**   | Tauri 2 (Rust), WPF (.NET Framework), Electron, PyInstaller, electron-builder                                                  |

</details>

## Now

<!-- Update this section whenever it changes. A stale "Now" reads worse than none. -->

- Local AI: the live app round on the new llama.cpp runtime, which turns on agent tools for Qwen 4 and gpt-oss, and qualifying the server for production.
- news_portal: running the test suite against PostgreSQL in CI and migrating to Wagtail 8.
- ExoBeast: validating online sessions over the public internet, behind NAT.
- XGB_P: physical validation of 3.0.0 in the Xbox mode, ahead of its first 3.0.0 release.

## Education

**Undergraduate Technology Degree (Tecnólogo) in Digital Games**, IESB, Brasília (expected December 2026)
