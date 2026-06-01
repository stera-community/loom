<div align="center">

# Stera Loom

**An autonomous coder — for everyone, not just coders.**

[⬇ Download for Mac](https://github.com/stera-community/loom/releases/latest) · [stera.se/loom](https://stera.se/loom) · [Docs](https://stera.se/loom/docs)

</div>

---

Describe what you want — a sentence, a half-idea, a rambling paragraph. Loom figures out what you meant, plans the project, writes all the code, reads its own code to catch its own mistakes, runs it, fixes what breaks, and hands you a finished app. You don't write any code. You don't read any code. Put a video on in Loom's lounge while it works.

> **Stera Loom is a downloadable application, not an open-source project.** This repository hosts the release downloads and documentation only — the app's source is proprietary.

## Download

A native Mac app, **signed and notarized by Apple** — it opens with no "unidentified developer" warning. macOS 13+.

| Mac | |
| --- | --- |
| **Apple Silicon** (M1–M4) | [Download 1.0.0 →](https://github.com/stera-community/loom/releases/latest) |
| **Intel** | [Download 1.0.0 →](https://github.com/stera-community/loom/releases/latest) |

Also available at **[stera.se/loom/download](https://stera.se/loom/download)**. Windows and Linux are on the roadmap below.

## What Loom builds (v1.0.0)

- **Single-page apps** — React + Vite. A tracker, a dashboard, a tool. Built apps run locally in `Documents/Loom Apps`.
- **Full-stack apps** — ask for accounts or a shared database and Loom scaffolds a self-hosted backend (FastAPI + SQLite) with **bcrypt/JWT auth** alongside the frontend. No third-party auth service; everything on your machine. It can even add a backend to an app that began as a simple single-page tool.
- **Multi-service systems — Architect mode** — describe a whole system (a web app + an API + a scheduled worker) and Loom plans the subsystems, builds each, and wires them together.
- **Change anything by asking — Apply Change** — open a built app, say what you want different, and Loom finds the right files, edits them, and restarts the app so you see it live.

## How to use it

1. **Install and sign in.** Drag Loom into Applications; sign in with a free [Stera account](https://stera.se/account) — it comes with 100 joules to start.
2. **Describe what you want.** A sentence or a paragraph.
3. **Watch a video while it works.** Your app opens a few minutes later.
4. **Change anything by asking.**

> **The trick: start small, then grow it.** Loom builds best when you begin with a simple first version — just the core idea — and add the rest gradually with Apply Change. A focused first build plus a handful of small changes beats one giant prompt every time.

Full walkthrough: **[stera.se/loom/docs](https://stera.se/loom/docs)**.

## Pricing

Pay-as-you-go. No subscription, no monthly fee, no expiring credits — one deposit, billed per request, usage visible in your account in real time. Loom works with every major model (Claude, GPT, Gemini, DeepSeek, Kimi, MiniMax) and routes each step to the right one: set your preferred models per role in model routing, or keep the defaults — and Loom escalates to a stronger model when a step needs it.

## Roadmap

*Directional, not a dated commitment.*

| Version | Focus |
| --- | --- |
| **1.0.0** _(current)_ | Autonomous coder for Mac (Apple Silicon + Intel). Single-page, full-stack (FastAPI + self-hosted auth), and multi-service **Architect mode**. Apply Change. Model routing + escalation. Pay-as-you-go. Signed + notarized. |
| **1.0.1** | **Reliability.** Build quality on larger / full-stack apps, smoother Apply Change, bug fixes. No new features. |
| **1.1.0** | **Wider — more of what Loom can build.** Native **iOS / Android**, realtime (**WebSocket / SSE**, **WebRTC**), push notifications (**APNs / FCM**), object storage (**S3**), search (**Elasticsearch**), **Twilio SMS**, and **blockchain**. Plus **Windows + Linux** desktop builds. |
| **1.2.0** | **Hands & local.** Loom-built apps that send email and drive the browser on your behalf; the on-device **Stera Mini** model; **voice** in and out. |

## Links

- Website — **https://stera.se/loom**
- Download — **https://stera.se/loom/download**
- Docs — **https://stera.se/loom/docs**
- Support — **support@stera.se**

---

<div align="center">© 2026 Top Science &amp; Tech · Made in Sweden 🇸🇪</div>
