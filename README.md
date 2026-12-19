# Hi, I'm Jay Kgope 👋

**AI automation developer from Gauteng, South Africa.** I find work that wastes people's time, design a system that does it automatically, and ship it to real users.

- 🔧 **What I do:** map a business process, design the automation, connect the APIs, build the web app around it, test it and keep it running
- 🚀 **What I've shipped:** [Bandza](https://www.bandza.co.za), a live festival app; a tender search engine that updates itself every day; and a full-stack coaching app running in production
- 🎯 **Looking for:** junior roles in AI automation, workflow automation (n8n / Make / Power Automate) or web development, plus freelance automation projects
- 📫 **Contact:** jobkgope1@gmail.com

---

## ⭐ Projects

### [Bandza](https://www.bandza.co.za) · [live demo](https://www.bandza.co.za/event/purple-skies)
A live companion app for South African festivals and events. People scan a QR code at the gate, with no app to download, and get the whole event on their phone.

- Live line-up with reminders, a live wall, rides and crew finder, live polls and a one-tap help line to event staff
- Organiser console for alerts, polls, the line-up and help requests, plus an owner's desk with organiser invite codes
- Four languages (English, Afrikaans, isiZulu and Setswana) and a low-data, offline-friendly mode
- Live updates pushed to every phone, with web push reminders; load-tested with 2,000 phones open at once
- Privacy policy, terms and automatic data clean-up (POPIA)

`TypeScript` `Next.js` `React` `Tailwind CSS` `Prisma` `SQLite` `Server-sent events` `Web Push` `Railway`

<sub>Bandza's code is private.</sub>

### [TenderFind SA](https://github.com/jaykgope1-gif/tenderfind-sa) · [live site](https://tenderfind.co.za/)
A mobile-first search engine for every open South African government tender, explained in plain English.

- Pulls new tenders every morning from National Treasury's eTenders open-data API
- Reads the tender PDFs to pick out briefing sessions, CIDB grades and the documents bidders must submit
- Builds and checks the whole static site before publishing, so a broken build never goes live
- Runs on a schedule with **GitHub Actions**, started by an **n8n** workflow that logs results and retries
- Costs nothing to host (GitHub Pages)

`JavaScript` `Node.js` `REST APIs` `PDF data extraction` `GitHub Actions` `n8n` `HTML/CSS`

### [CoachOS](https://github.com/jaykgope1-gif/coachosai) · [live beta](https://coachos-etazs.ondigitalocean.app)
A full-stack web app for fitness coaches: client programs, weekly check-ins and progress tracking, with AI drafting the repetitive parts for the coach to review.

- AI program builder, AI check-in summaries and suggested WhatsApp replies
- Coach accounts with invite-only sign-up, an admin panel and an activity log
- Database migrations, automated tests (including data-isolation tests), Docker build
- Deployed on DigitalOcean with a managed MySQL database, daily backups and uptime alerts

`TypeScript` `React` `tRPC` `Express` `Drizzle ORM` `MySQL` `Docker` `Vitest` `LLM APIs`

### [MiroFish Reaction Tests](https://github.com/jaykgope1-gif/mirofish-runner)
Python tooling that runs "reaction tests": a simulated audience of AI agents reacts to an ad or offer, then every simulated member is interviewed, so a business can spot objections before it spends money. Built on the open-source [MiroFish](https://github.com/666ghj/MiroFish) engine.

`Python` `LLM APIs` `multi-agent simulation`

---

## 🧰 Tools I use

**Automation:** n8n · Make · GitHub Actions
**Code:** JavaScript · TypeScript · Python · HTML/CSS · SQL
**Web:** React · Next.js · Node.js · Express · tRPC · Tailwind CSS
**Data & hosting:** MySQL · SQLite · Prisma · Drizzle ORM · Docker · DigitalOcean · Railway · GitHub Pages
**AI:** Claude Code · LLM APIs · AI agents

---

## How I work
- **I own the whole thing:** I talk to the users, decide what to build, design how it works, build it, deploy it and fix it when it breaks.
- **Nothing ships unchecked:** automated tests, a build check that blocks a broken release, and a test from a real user's point of view.
- **I build for reliability:** scheduled jobs with retries and logging, uptime alerts, daily database backups with a tested restore.
- **Plain-English documentation,** so anyone can run what I build.
- **Privacy first:** no personal data in code or AI tools (POPIA).
