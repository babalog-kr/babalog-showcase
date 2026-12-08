<p align="center">
  <img src="assets/social-preview.png" alt="BABALOG — 280 days, prepared together." width="100%">
</p>

# BABALOG

**280 days, prepared together.**
A mobile-first pregnancy companion that helps expecting moms *and* dads plan, share and celebrate the pregnancy as a team.

> **Status (December 2026):** not launched yet. The core product is built and verified in a local development environment, and we are preparing a private beta in Korea. See [Current status](#current-status) for exactly what is done and what is still pending.
>
> **Who is behind it:** BABALOG is an independent project by a solo developer based in South Korea. It is a personal development project. No business is registered, and there is no company, team, investor or partner behind it. "We" in this document refers to the BABALOG project.
>
> This repository is a public project overview. It contains documentation and images only. The service source code is private.

---

## The name

**BABALOG (바바로그)** joins *baba*, the sound of a baby's first babbling, with *log*, a record. It stands for a baby's first words and the record a couple keeps together while they wait for them.

The logo is a speech bubble with a babbling wave inside. A small sage leaf at the tail stands for the record both parents keep.

## The problem

Most pregnancy apps are built for one person: the mother. They are good at weekly facts, but the real work of preparing for a baby, such as hospital visits, paperwork, budgets, baby gear and postpartum care, falls to her by default. Partners who want to help often don't know what needs doing or when.

BABALOG starts from one idea:

> *She carries the pregnancy. Preparing for it is something we share.*

## What makes it different

- **Built for two from day one.** Mom and dad each have a home screen for their role. Both homes work from the same shared due date and preparation list.
- **Turns information into actions.** Weekly guides connect to concrete preparation steps that say what, when, why and how. Each step has a source and a review status.
- **Asking for help is part of the design.** "Dad Missions" let mom send a kind, specific request. Dad accepts it, schedules it and reports back.
- **Privacy is designed in.** Linking partner accounts shares nothing by itself. Each person decides what to share, and can withdraw it later.
- **Moments worth sharing.** Interactive pregnancy announcements and gender reveals that family can open from a link without signing up.

---

## Features

<p align="center"><img src="assets/feature-home.png" alt="Mom's and dad's home screens" width="100%"></p>

### Personalized Pregnancy Companion
Each partner gets a home for their role. Both are based on the week of pregnancy and the D-day from a profile the mother chooses to share.
- **Mom's home:** this week's tasks and the help she has asked for.
- **Dad's home:** requests from his partner and tasks he can pick up himself.

The value is that neither partner has to translate the pregnancy for the other.

<p align="center"><img src="assets/feature-guide.png" alt="Weekly guides and shared preparation" width="100%"></p>

### Pregnancy Weekly Guides
Week-by-week guides for weeks 4–40. Weeks that are not yet published are clearly marked as "in preparation" instead of being filled with unreviewed text. Guides link to related preparation steps, so reading leads to doing.

### Shared Pregnancy Preparation Checklist
Preparation steps such as choosing a delivery hospital, government support applications or postpartum care booking are broken into small actions.
- **Timing:** each action has a recommended timing.
- **Ownership:** each action has a suggested owner, which the couple can change.
- **Progress:** personal progress and the couple's shared required tasks are tracked separately, so no one is graded.

<p align="center"><img src="assets/feature-dad-missions.png" alt="Dad Missions" width="100%"></p>

### Dad Missions (아빠 찬스)
Mom picks a preparation task or writes her own request, chooses a tone and previews it as a letter before sending.
- **Dad:** accepts it, proposes a time, checks off sub-tasks and shares the result.
- **Mom:** can say thank you.
- **Before accounts are linked:** a request can still be sent through a share link.

Message templates are the default. An optional AI drafting feature exists, but the user always reviews the text before sending.

<p align="center"><img src="assets/feature-couple.png" alt="Couple activities" width="100%"></p>

### Couple Activities
Light activities give couples a reason to talk and to come back, not a score to compete on:
- **Guess each other:** answers stay locked until both partners submit.
- **Daily mood:** shared with the partner only when chosen.
- **Couple polls:** private individual votes, published as aggregate results.
- **Pregnancy quizzes:** with explanations that link to the guides.

### Baby Name Tournament
Compare name candidates head-to-head in 8, 16 or 32-name brackets. Couples can save favorites and, with consent, compare their picks.

### Private Pregnancy Memories
"Our 280 Days" is a private album organized by date and week of pregnancy. Each item is shared with the partner only by choice, and the owner can export their own data.

<p align="center"><img src="assets/feature-announcement.png" alt="Pregnancy announcement" width="100%"></p>

### Pregnancy Announcement (임밍아웃)
Write a short letter, add up to three photos and send a link. Family and friends open it in the browser without signing up.
- **Themes:** Letter and BABY QUEST, a pixel-art adventure.
- **Sharing:** the sender controls the share period, QR code, revoke and delete.
- **Player versions:** new links play the event player v3, with richer scenes for every theme. Links created earlier keep playing with the version they were created with.

<p align="center"><img src="assets/feature-gender-reveal.png" alt="Interactive gender reveal" width="100%"></p>

### Interactive Gender Reveal
Guests play through a short story before the reveal. There are two themes, SPACE BABY and FAIRY TALE.
- **Kept secret until the end:** the server sends the result only after the guest taps reveal. Nothing about the result is in the page or the network traffic before that.
- **Optional quiz:** guests can guess first; guesses are not stored.

<p align="center">
  <img src="assets/event-demo-space.gif" alt="SPACE BABY gender reveal in event player v3" width="640"><br>
  <sub>SPACE BABY reveal in event player v3, recorded in the development environment with synthetic sample data.<br>
  Full demo of all four themes: <a href="assets/event-demo.mp4">event-demo.mp4</a> (61 s, no sound).</sub>
</p>

<p align="center"><img src="assets/feature-travel.png" alt="Babymoon travel planner" width="100%"></p>

### Babymoon Travel Planner
- **Destinations:** suggested by transparent rules (no AI recommendations), based on travel dates and the week of pregnancy.
- **Itineraries:** generated automatically, with daily walking load, rest stops and editable stops.
- **Maps:** self-hosted detailed maps for Fukuoka, Osaka and Sapporo, built from OpenStreetMap data with attribution.
- **Planning together:** couples can plan alone or together; a shared plan needs both partners' consent.

<p align="center"><img src="assets/feature-shopping.png" alt="Baby product shopping guide" width="100%"></p>

### Baby Product Shopping Guide
Built for babymoon trips to Japan, where many Korean parents buy baby essentials.
- **Like-for-like price comparison:** the same model, size and pack is compared across three routes: buying in Japan, ordering from overseas, and buying in Korea. Exchange rates, shipping, tax, sources and check dates are shown.
- **Honest totals:** reference prices are kept separate from confirmed prices, and unknown costs are never estimated.
- **Stores on the trip map:** stores that carry an item link to the travel map, and a store visit can be added to the itinerary.
- **Shared list:** a personal shopping list, and a list shared with the partner by consent.

---

## Technology

| Area | What we use |
|---|---|
| Web app | Next.js 16 (App Router), React 19, TypeScript |
| Data | PostgreSQL, Prisma 7, Zod for validation |
| Accounts | Better Auth (email verification codes; Kakao OAuth support, real-account check pending) |
| Maps | MapLibre GL with self-hosted PMTiles (OpenStreetMap data, Protomaps) |
| Notifications | In-app notifications, Web Push (VAPID) with a service worker |
| Media | sharp for server-side image processing |
| Infrastructure | Docker Compose for local and staging environments |
| Mobile | Mobile-first responsive web; Android and iOS apps planned as Flutter WebView shells |

### Architecture

```
            Browser (mobile-first web)  ──  future Flutter WebView apps
                         │
                ┌────────┴─────────────────────────────┐
                │  Next.js application                  │
                │  • User web app (home, guide,         │
                │    together, my page)                 │
                │  • Admin CMS                          │
                │  • API routes with per-user and       │
                │    per-couple authorization           │
                │  • Event player: static,              │
                │    CSP-restricted client modules      │
                └──────┬──────────────────┬─────────────┘
                       │                  │
                 PostgreSQL         Background workers
            (content, accounts,    (web push delivery,
             couples, missions,     album processing,
             trips, events)         cleanup)
                       │
              Self-hosted map tiles (PMTiles)
```

### Content management system
An internal CMS manages articles, weekly guides, preparation steps, quizzes, polls, baby-name catalogs, travel places and baby products.
- **Review workflow:** separate draft and published versions, preview, review history, and JSON import and export.
- **Publishing rules by category:** medical, administrative and safety content each have their own rules. Medical and safety content needs source and review checks before it can be published.

### Privacy and selective sharing between partners
- **Linking shares nothing by itself.** Partners link accounts through a 72-hour invite. After linking, each piece of data is shared only with explicit consent, and each partner can withdraw it later.
- **Personal and shared data are separate.** Personal records and shared records live apart. Unlinking a couple or deleting an account cuts off access on the server.
- **Users control their data.** They can download their data, withdraw consent and delete their account.
- **AI requests are minimal.** Optional AI message drafts send only tone and format instructions to the provider. The pregnancy details and task text stay on BABALOG's server. Usage and cost limits are enforced in the database.
- **Reveal secrets stay on the server.** Gender reveal results stay server-side until the guest's reveal action. Shared links can be revoked at any time.

---

## Current status

We separate what is **built**, what is **verified in development**, and what is **still pending before launch**.

| Area | Status |
|---|---|
| Accounts, pregnancy profile, partner linking and selective sharing | Built · verified in the local development environment |
| Role-based homes, Dad Missions, shared preparation | Built · verified in development |
| Couple activities, baby name tournament, private album | Built · verified in development |
| Admin CMS with import/export and publishing rules | Built · verified in development |
| Babymoon planner with maps and shared trips | Built · verified in development |
| Shopping guide with price comparison and shared list | Built · verified in development. 24 products are drafted in the CMS; **the catalog is not yet published** |
| Pregnancy announcement and gender reveal | Built · verified in development. New links use event player v3; links created earlier keep their v1/v2 player. Receiving was checked in Chromium and WebKit |
| Weekly guides (weeks 4–40) | Drafts for all 37 weeks exist; 3 are published in development. **The rest await medical and editorial review** |
| Fetal development illustrations | Drawn, **awaiting medical review**, not shown in the service |
| AI message drafts | Built, **disabled by default**. Real-world quality and billing checks are pending |
| Web push | Verified locally. Delivery through real push providers is pending |
| Real devices (iOS Safari, Android, Flutter WebView), public HTTPS and production infrastructure | **Pending** (part of beta preparation) |

**Quality checks used throughout development:**
- ESLint, TypeScript and production builds on every phase.
- An automated test suite: 137 default tests, plus database integration tests run separately.
- Browser checks from 320px to 1280px wide.
- Isolated databases with synthetic test accounts for multi-user flows.

## Roadmap

1. **Private beta preparation:** production infrastructure and HTTPS, real-device testing, privacy notices and data-retention checks, medical review and publication of the first guide content, product catalog publication.
2. **Private beta in Korea:** a small group of expecting couples. We plan to measure partner invite and linking rates, Dad Mission use and completion, and weekly return visits by couples. Only the minimum data needed is collected.
3. **After the beta:** Android and iOS apps (Flutter WebView with native push) and local government support information. A community is considered only once there is real demand.

## About this repository

- **What it is:** a public overview of BABALOG, an individual, pre-launch project, for program applications and potential collaborators.
- **Screenshots:** every screenshot is a real BABALOG screen captured from development verification runs with **synthetic test accounts and data**. No real user data is shown.
- **Travel photos and maps:** destination photos in the travel screens come from Wikimedia Commons and are credited inside the app:
  - [Ōhori Park, Fukuoka](https://commons.wikimedia.org/wiki/File:%C5%8Chori_Park_The_Ayameshima_%C5%8Chorik%C5%8Den_Ch%C5%AB%C5%8D-ku_Fukuoka_20260721_170348.jpg) by Hirho, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), resized and cropped.
  - [Dōtonbori, Osaka](https://commons.wikimedia.org/wiki/File:Dotonbori,_Osaka_-_DSC05755.JPG) by Daderot, [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
  - [Ōdōri Park, Sapporo](https://commons.wikimedia.org/wiki/File:20240923_Sapporo_Odori_Park.jpg) by ノボホショコロトソ, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), resized and cropped.
  - Map data © OpenStreetMap contributors ([ODbL](https://opendatacommons.org/licenses/odbl/)), map style and tiles by Protomaps.
- **Event demo photos:** the photos inside the event demo are code-drawn sample images made for testing, not real photos.
- **Medical content:** nothing here is medical advice. Pregnancy guidance in BABALOG is published only after the review steps described above.

## Copyright and licenses

**Original BABALOG material (© 2026 the BABALOG developer, all rights reserved).** This covers:
- the README text;
- the BABALOG logo, symbol and brand graphics;
- the service illustrations shown in the screens;
- the feature images, social preview, demo video and GIF;
- the code-drawn sample photos.

The logo, brand graphics and service illustrations were made for this project as script-drawn vector artwork, without generative AI image tools. Text in the images is rendered with Noto Sans CJK KR (SIL Open Font License 1.1). This repository does not grant a license to reuse any of this material.

**Third-party material, under its own license.** This material is not covered by the copyright notice above:
- the three Wikimedia Commons photos listed under *About this repository*, under CC BY 4.0 or CC0 1.0 as noted;
- map data © OpenStreetMap contributors (ODbL), with tiles and style by Protomaps.

**Name and trademark.** "BABALOG" and "바바로그" are used as the project's name. They are **not registered trademarks**, and a trademark search has not been completed.
