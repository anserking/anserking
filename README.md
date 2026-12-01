# Hi, I'm Anser 👋

**Syed Muhammad Anser.** I build AI agents, software, and websites that solve practical problems.

- 🎓 Computer Science student at Bahria University, Karachi (expected May 2029)
- 🏢 Founder of **Ultrolon Studio**, freelance software engineer since November 2020
- ⭐ Level 2 seller on Fiverr with **100+ orders**
- 🧠 Focused on AI agents (LangGraph, FastMCP) and 3D web experiences (Three.js)
  
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://anser.is-a.dev/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ultrolon-studio)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:anser@ultrolonstudio.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/923190352268)
[![CV](https://img.shields.io/badge/Download_CV-000000?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1QxpQbqIM-0BMPcDurbOexfSwwOIVPhGR/view?usp=sharing)

---

## 👀 What this page is

This is a plain record of what I have built, why I built it, and what I am working on now. Some projects are live, some are experiments, and some are paused. Each one is labeled with its real status, and each one has a link so you can check it yourself.

## 🔭 What I'm doing now

- **Tech Team Co-Lead, SuperComp '26.** I work on our custom competition portal, digital scoring, and lab setup, and I led the Speed Programming competition.
- **Aurelian Living.** A 3D furniture material viewer with a live configurable product, protected by Secure3JS.
- **Secure3JS.** Encrypted 3D model delivery. It is live and available to purchase, with a free tier.
- **Studying** for my B.S. in Computer Science while building client work through Ultrolon Studio.

## 🛠️ Projects

| Project | What it does | Status |
| --- | --- | --- |
| [**Secure3JS**](#secure3js) | Encrypts 3D GLB models and decrypts them at runtime | ✅ Live, free tier available |
| [**Aurelian Living**](#aurelian-living) | Lets visitors compare furniture materials on a 3D model | ✅ Live site |
| [**WayFind**](#wayfind) | Case-search agent that links missing and found person reports | 🚧 Work in progress |
| [**ClinicBell**](#clinicbell) | Patient and clinic PWA, built in about 8 hours at a hackathon | 🧪 Hackathon prototype |
| [**Recordly Focus Mode**](#recordly-focus-mode) | Open-source pull request that hides notifications during recordings | 📬 Proposed contribution |
| [**Fossils**](#fossils) | Action-adventure game made in Unreal Engine 5 | ⏸️ Paused hobby project |

Expand any project below for the reasoning, the stack, and the links.

---

<a id="secure3js"></a>
### 🔐 Secure3JS

**Why I built it.** While building Aurelian Living, I noticed that anyone could download a 3D model from the browser's Network tab. I wanted to make that extraction harder while keeping a GLB-based workflow.

**What it does.** Models are encrypted before delivery and decrypted at runtime for display with Three.js. The goal is to make extraction harder, not impossible.

**How it is built.**
- Electron desktop app with a local Java Spring Boot processing service
- Separate identity and licensing server; Paddle handles checkout and issues a signed license after the payment webhook
- AES-GCM encryption with a fresh random IV for each file
- Browser runtime in JavaScript and Three.js

**Proof.**
- Live product, available to purchase with a free tier
- Pitched at the 2026 P@SHA ICT Awards; advanced to the final round in the Tertiary Students subcategory

**Links:** [Website](https://secure3js.ultrolonstudio.com/) · [npm package](https://www.npmjs.com/package/secure3js) · [Sample integration code](https://github.com/anserking/Secure3JS-Sample-Code)

---

<a id="aurelian-living"></a>
### 🛋️ Aurelian Living

**Why I built it.** A furniture buyer cannot judge how a material looks until it is on the furniture. I wanted visitors to compare materials available in Pakistan, such as Lasani, sheesham, and oak, on a 3D model before choosing.

**How it is built.**
- Next.js and React storefront
- Three.js 3D viewer
- TanStack Query for product data
- NestJS and TypeORM API with PostgreSQL
- Secure3JS protects model delivery for the live configurable product

**Links:** [Live site](https://aurelian-living.vercel.app/) · [Configurable product example](https://aurelian-living.vercel.app/en/all-products/arden-breeze-outdoor-dining-table)

---

<a id="wayfind"></a>
### 🔎 WayFind

**Why I built it.** I saw missing-children reports shared across scattered WhatsApp groups. A family searching in one city might never see a found-child report from another. WayFind is meant to bring those reports together and surface possible matches for human review.

**How it is designed.**
- LangGraph agent with FastMCP tools for intake, database queries, and status checks
- Pydantic turns a free-text report into structured fields such as age, clothing, and location
- PostgreSQL metadata filters narrow candidates before image or vector similarity checks
- Guardrails: tool allowlists, loop limits, confidence thresholds, and human review before any family is contacted

**Status.** Work in progress. The privacy and search goals are design intentions, not a live service, and the system has not been validated for child safety.

**Stack:** Python, FastAPI, LangGraph, FastMCP, Pydantic, PostgreSQL, React

---

<a id="clinicbell"></a>
### 🩺 ClinicBell

**Why I built it.** It started at my first hackathon, GDG Kolachi Builders Day. The team discussed the idea together, and I took on the technical build. The goal was to help doctors keep patient records and make follow-ups easier.

**What I built in about 8 hours.**
- Deployed PWA with patient login
- Prescription photo storage and extraction
- Medication information
- Role-specific views for doctors, staff, and patients
- Dictation and follow-up drafting

**Limits, stated plainly.** Automatic WhatsApp reminders were planned but not built; the app opens a prefilled message for a person to send. ClinicBell is a hackathon prototype, not clinically validated software.

**Stack:** React, TypeScript, Node.js, Express, PostgreSQL (Neon), browser speech recognition, PWA

---

<a id="recordly-focus-mode"></a>
### 🎥 Recordly Focus Mode (open-source contribution)

**Why I built it.** Notifications pop up during screen recordings and live presentations, and they end up in the footage. I proposed a Focus Mode switch in Recordly's HUD so the person recording can suppress them.

**Proof.** [Pull request #976](https://github.com/webadderallorg/Recordly/pull/976) on the Recordly repository.

**Status.** A proposed contribution, not a released feature.

**Stack:** Electron, TypeScript, React, IPC, Jest

---

<a id="fossils"></a>
### 🎮 Fossils (game project)

**Why I built it.** I have been interested in how games work since school. I drew 2D and 3D art and tried to build game functionality myself. Fossils is where I practice problem-solving at a larger scale.

**The game.** An action-adventure set in a post-collapse world where nature reclaims abandoned cities. The protagonist seeks revenge after the death of his wife and gets pulled into a wider conspiracy.

**What I built.** Combat, animation, enemy AI, and original 3D assets in Unreal Engine 5 using C++, behavior trees, motion matching, and rigging. The story is the intended narrative; not every sequence is playable yet.

**Status.** Paused until I have time to return to it.

**Proof:** [Game trailer](https://youtu.be/788EWAnjGU8)

---

## 🧰 Skills

**Languages:** Python · TypeScript · JavaScript · Java · C++ · SQL · HTML · CSS

**AI and backend:** FastAPI · LangGraph · FastMCP / MCP · Pydantic · NestJS · Express · Spring Boot · Node.js

**Web, 3D, and desktop:** React · Next.js · Three.js · WebGL · Electron · Progressive Web Apps

**Data and tools:** PostgreSQL · Redis · Docker · Git · GitHub Actions · Linux · Web Crypto API

**Game development:** Unreal Engine · behavior trees · motion matching · 3D modeling · rigging

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Unreal Engine](https://img.shields.io/badge/Unreal_Engine-313131?style=flat-square&logo=unrealengine&logoColor=white)

---

## 🏆 Community, competitions, and learning

- **Bahria University Computing and Innovative Society (BUCIS):** tech team member. Helped build the Coders Clash v3.0 event website, and now serve as Tech Team Co-Lead for SuperComp '26.
- **Technofest Pakistan, Speed Programming:** placed 5th out of more than 50 teams in my first semester.
- **PROCOM '26 (FAST-NUCES):** reached the top ten in competitive programming.
- **GDG Kolachi Builders Day Hackathon:** selected from 1,100+ applicants, one of 120 participants.
- **Online courses:** Stanford Online Game Theory; CyberSavvy courses in Linux and cybersecurity.

**Reading list:** *Fundamentals of Software Architecture*, *Atomic Habits*, *Essentialism*, *Hyperfocus*, *Rework*, *The Courage to Be Disliked*

---

## 📬 Let's talk

If you are building something with 3D on the web, AI agents, or a product that needs a developer who ships, reach out.

- Email: [anser@ultrolonstudio.com](mailto:anser@ultrolonstudio.com)
- LinkedIn: [ultrolon-studio](https://www.linkedin.com/in/ultrolon-studio)
- WhatsApp: [+92 319 0352268](https://wa.me/923190352268)
- CV: [Download](https://drive.google.com/file/d/1QxpQbqIM-0BMPcDurbOexfSwwOIVPhGR/view?usp=sharing)
