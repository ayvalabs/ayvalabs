<div align="center">

# 🐾 OpenPaw

### An open-source AI companion robot for pets — built in public.

A playful little robot that keeps your pet company while you're out, watches over
their wellbeing, and gets smarter over time. Firmware → app → on-device AI →
pet-health models, all developed in the open.

<!-- TODO: swap in real handles once finalized -->
[![License: MIT](https://img.shields.io/badge/License-MIT-14b8a6.svg)](LICENSE)
[![Build in public](https://img.shields.io/badge/building-in%20public-ff69b4.svg)](#-follow-the-build)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2.svg)](https://discord.gg/openpaw)
[![X](https://img.shields.io/badge/X-@OpenPaw-000000.svg)](https://x.com/OpenPaw)

</div>

---

## 🐶 Why

Most pets spend ~8 hours a day home alone. Owners worry: *Are they eating? Anxious?
Acting sick?* OpenPaw is a small, affordable robot that plays with your pet, lets you
check in from your phone, and quietly learns the everyday signals — appetite,
activity, restlessness — that hint at how they're really doing.

We're building the whole stack **in the open** so makers, pet owners, and vets can
follow along, contribute, and trust what's running on a device in their home.

## 🧩 What we're building

| | |
|---|---|
| 🤖 **The robot** | ESP32-based, starts as a rolling "ball", grows into a walking companion with a laser-pointer toy, camera, and temp/motion sensors. |
| 📱 **The app** | Flutter app to set up over Wi-Fi, drive it, watch the live video feed, and see your pet's daily activity. |
| 🧠 **The brain** | A two-layer design: a real-time *instinct* layer on the robot + an *AI cognition* layer for understanding behavior. |
| ❤️ **Pet health** | On-device signals mapped to real veterinary indicators, building toward a privacy-respecting pet-wellness model. |

## 📦 The repositories

| Repo | What's inside |
|---|---|
| [**openpaw-firmware**](https://github.com/ayvalabs/openpaw-firmware) | ESP-IDF firmware — gaits, sensors, OTA updates |
| [**openpaw-hardware**](https://github.com/ayvalabs/openpaw-hardware) | PCBA + mechanical CAD for the robot |
| [**openpaw-website**](https://github.com/ayvalabs/openpaw-website) | Next.js marketing site + email waitlist |
| [**openpaw-ml**](https://github.com/ayvalabs/openpaw-ml) | Pet-health knowledge + signal-to-sensor mapping |
| [**openpaw-docs**](https://github.com/ayvalabs/openpaw-docs) | Vision, architecture, protocol, roadmap |
| [**openpaw-marketing**](https://github.com/ayvalabs/openpaw-marketing) | Build-in-public automation (push → Discord/Telegram/X) |
| 🔒 *openpaw-app* | The companion app — kept private (user data surface) |

> Each repo is **MIT licensed**. The AI dataset and trained models stay private —
> the *knowledge* is open, the *proprietary pet data* is the part we protect.

## 🏗️ Architecture — the two-layer brain

```
        ┌─────────────────────────────────────────────┐
        │   AI cognition layer  (phone / cloud)         │
        │   behavior understanding · health signals     │
        └───────────────▲───────────────┬───────────────┘
                        │ sensor data   │ high-level commands
        ┌───────────────┴───────────────▼───────────────┐
        │   Instinct layer  (ESP32, real-time)           │
        │   gaits · reflexes · single-token serial proto │
        └───────────────────────────────────────────────┘
```

Real-time motion never waits on the network; intelligence rides on top. Updates
reach the robot via **app-mediated OTA** — the phone pulls a signed build from
GitHub Releases, verifies its checksum, and streams it to the board.

## 🗺️ Roadmap (snapshot)

- [x] Project scaffolding, open-source repos, build-in-public automation
- [ ] Replicate the ESP32 ball firmware in ESP-IDF + OTA
- [ ] Add laser-pointer toy + temperature/motion sensors
- [ ] Flutter app: onboarding, remote control, live video
- [ ] Edge data collection → pet-health signals
- [ ] Walking companion hardware v2
- [ ] Crowdfunding launch

Full detail in [openpaw-docs/roadmap.md](https://github.com/ayvalabs/openpaw-docs/blob/main/roadmap.md).

## 📣 Follow the build

- ⭐ **Star** the repos above — it genuinely helps us reach more makers
- 🐦 **X:** [@OpenPaw](https://x.com/OpenPaw) — devlog, almost daily
- 💬 **[Discord](https://discord.gg/openpaw)** · ✈️ **[Telegram](https://t.me/OpenPaw)** — live build-log feed + community
- 📩 **Waitlist:** be first to back the crowdfunder *(via the website)*

## 🛠️ Tech stack

`ESP-IDF / C`  ·  `Flutter / Dart`  ·  `Next.js / TypeScript`  ·  `Python`  ·  `KiCad`

## 📄 License

MIT, per repository. © 2026 aeropriest / Ayva Labs.

<div align="center"><sub>Made with 🐾 — building in public, one commit at a time.</sub></div>
