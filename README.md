<a href="https://chimi.pro">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img alt="Nico Patarino. Staff+ Mobile Engineer, speaker and host of the Chimichurri Code podcast. Stories that push careers forward." src="assets/banner-light.png" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://chimi.pro"><b>chimi.pro</b></a> ·
  <a href="https://chimi.pro/sobre-mi">About</a> ·
  <a href="https://chimi.pro/charlas">Talks</a> ·
  <a href="https://chimi.pro/proyectos">Case studies</a> ·
  <a href="https://chimi.pro/podcast">Podcast</a> ·
  <a href="https://www.chimichurreria.com/">Newsletter</a> ·
  <a href="https://linkedin.com/in/npatarino">LinkedIn</a>
</p>

## Hi, I'm Nico.

Staff+ Mobile Engineer based in Madrid. Thirteen years building Android, iOS and React Native apps, nearly five of them as **Staff Mobile Engineer at Eventbrite**, on the mobile platform behind apps with around 90 M monthly users. I've been speaking at conferences since 2013, I host the **Chimichurri Code** podcast, and I write for engineers who already know how to code and want to know where they're heading.

My topic is the jump from senior to Staff+. It isn't "senior, but more". It's a different game. I explain it from the code when it helps, and from reading the system most of the time.

I also build. Apps, and the AI processes behind them: most of what you see below was written with coding agents (Claude Code and Cursor) working from specs I write first, and some of it is AI itself. Lately I've gone one step further: an **Android factory** where agents take a ticket all the way to a reviewed pull request, and an office where I watch them work. [How I build with AI](#how-i-build-with-ai).

<sub>Most of my talks, writing and podcast are in Spanish. Mentoring and talks are available in Spanish or English.</sub>

### Now · December 2026

- **1:1 mentoring** for senior engineers and tech leads growing on the IC track. It starts with a free 30-minute career design session. [How it works](https://chimi.pro/mentorias).
- **Talks** for your event, in Spanish or English. [Archive and info for organizers](https://chimi.pro/charlas#organizadores).

## What I built

Case studies with the problem, what we decided, what went wrong and what I'd do differently. <sub>(in Spanish)</sub>

| Case | In one line |
|---|---|
| [From monthly to weekly releases](https://chimi.pro/proyectos/de-releases-mensuales-a-semanales) | Shipping every week on apps with around 90 M monthly users, and what we broke along the way. |
| [From native to React Native without breaking the team](https://chimi.pro/proyectos/de-nativo-a-react-native) | From a small native team to a mobile community of 100+ contributors across about 10 teams. |
| [Measuring what matters with Time-to-Interact](https://chimi.pro/proyectos/medir-time-to-interact) | One tracker for Android, iOS and React Native, so performance debates run on data. |
| [Over-the-air localization](https://chimi.pro/proyectos/localizacion-over-the-air) | Changing a string in twelve languages went from a week to seconds. |
| [A rebrand as interim EM](https://chimi.pro/proyectos/rebrand-como-interim-em) | Kill switches, rollback and hotfix playbooks, so the launch didn't hang on a single date. |
| [Accessibility with Axe in CI](https://chimi.pro/proyectos/accesibilidad-axe-y-rag) | Axe in CI/CD plus an AI (RAG) pipeline that proposes fixes a person reviews. |
| [“Draw your search” at idealista](https://chimi.pro/proyectos/dibuja-tu-busqueda-idealista) | A 2016 feature that's still alive, refactored in phases instead of rewritten. |

<details>
<summary><b>Career</b> (2009 – 2026)</summary>
<br>

| Period | Role | Where |
|---|---|---|
| 2021 – 2026 | Staff Mobile Engineer · Interim EM for the app rebrand | Eventbrite |
| 2020 – 2021 | Principal Android Engineer | Tymit |
| 2018 – 2020 | Senior Software Engineer | Tuenti (Telefónica) |
| 2015 – 2018 | Android Tech Lead | idealista |
| 2014 – 2015 | Android Tech Lead | Techedge |
| 2013 – 2014 | Senior Android Developer | Qualcomm |
| 2011 – 2013 | Product Mobile Manager / Android | Nibble Software (Wifipass, 5 M+ downloads) |
| 2009 | J2EE Web Developer (intern) | Sun Microsystems |

Computer Engineering at Universidad Carlos III de Madrid, with an Erasmus year at TU Graz. Full story at [chimi.pro/sobre-mi](https://chimi.pro/sobre-mi).

</details>

## Building now

What I'm working on. Cards marked “private repo” have no public code; they link to the live product when there is one.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/project-android-factory.jpg" alt="Android Factory pipeline: eleven agent phases from intake to merge gate, each with its model, and the numbers of the factory">
      <h3>Android Factory</h3>
      From a ticket to a reviewed pull request with no human in the loop until the merge gate asks for one. Each phase (PRD, tech design, red tests, build, four validators, judge) is a short-lived Claude Code agent with its own model and tools; a Python state machine decides what runs next. Hooks and the build enforce the rules, not prompts. It has already merged 373 pull requests into three Android apps, and any ticket can be handed out to another local AI tool and come back for a review-only round.<br>
      <sub>Python · SQLite · Claude Code CLI · Linear · GitHub · Kotlin + Compose harness · private repo</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/project-factory-office.jpg" alt="Factory Office: a pixel-art office where every factory agent has a desk, with speech bubbles showing the tool each one is using and a side panel with tickets and log">
      <h3>Factory Office</h3>
      How I watch my agents work. A pixel-art office where every agent of the factory has a desk: it sits down when the pipeline hands it a ticket, its bubble shows the tool it is using right now, it walks the ticket to the next desk, and it goes for coffee when there's nothing to do. A red beacon means the factory is waiting on me. Read-only, it never controls anything.<br>
      <sub>Python stdlib server · one self-contained HTML page · every sprite drawn in code · also inside Hey Nico! · private repo</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/project-sukaro.jpg" alt="Three Sukaro Android screens rendered with sample data: current glucose with a daily chart, insulin reports and time in range">
      <h3>Sukaro</h3>
      A glucose tracker for living with type 1 diabetes. It pulls FreeStyle Libre readings from LibreView and shows them next to the insulin, food, workouts and weight you log, with medication reminders and time-in-range reports.<br>
      <sub>Kotlin · Jetpack Compose · Room · Firebase + Cloud Functions · React web dashboard · 100% built by AI agents inside a custom harness · private repo</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/npatarino/hey-you"><img src="assets/project-hey-you.jpg" alt="Hey You! alert: a full red screen with a countdown and a Join meeting button"></a>
      <h3><a href="https://github.com/npatarino/hey-you">Hey You!</a></h3>
      One minute before every meeting, your whole screen turns red. A macOS menu-bar app that reads Google Calendar.<br>
      <sub>Swift 6 · SwiftUI + AppKit · The Composable Architecture · built end to end with Claude Code · heading to the Mac App Store</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/project-chimi-life.jpg" alt="Illustration of the Chimi Life vault: type folders on one side, the agent harness with personas, specs, skills and scripts on the other">
      <h3>Chimi Life</h3>
      My second brain, run like a codebase: one Obsidian vault in Git where folders say what a note is, every rule is an OpenSpec spec, and AI agents work through shared personas, skills and Python scripts.<br>
      <sub>Obsidian · Markdown + YAML · OpenSpec · Python · AI agent harness · private repo</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/npatarino/cv-talks"><img src="assets/project-talks.jpg" alt="Cover slide of the talk El mito de la productividad tóxica in the cv-talks player"></a>
      <h3><a href="https://github.com/npatarino/cv-talks">cv-talks</a></h3>
      My local-first slide system: every talk is Markdown versioned in Git, with an editor, speaker view, phone remote and offline mode.<br>
      <sub>Eleventy · Bun · 43 templates · built with AI agents · <a href="https://talks.chimi.pro">talks.chimi.pro</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://chimi.pro"><img src="assets/project-chimi-pro.jpg" alt="chimi.pro home page"></a>
      <h3><a href="https://chimi.pro">chimi.pro</a></h3>
      My site: articles, talks, podcast, engineering case studies and mentoring. Static, with search, RSS and light/dark mode.<br>
      <sub>Astro 7 · Preact · Pagefind · Cloudflare Workers</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/npatarino/cv-design-system"><img src="assets/project-design-system.jpg" alt="The color recipes of the Chimichurri Code design system"></a>
      <h3><a href="https://github.com/npatarino/cv-design-system">Chimi design system</a></h3>
      Single source of truth for tokens, fonts, color recipes, site chrome and SEO across the whole ecosystem. Light and dark themes from the same JSON.<br>
      <sub>Style Dictionary v4 · CSS custom properties · Astro · spec-driven with OpenSpec · <a href="https://www.npmjs.com/package/@chimichurricode/design-system">npm</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://brand.chimi.pro"><img src="assets/project-brand.jpg" alt="Cover of the Chimichurri Code brand book"></a>
      <h3><a href="https://brand.chimi.pro">Chimichurri / Brand</a></h3>
      A living brand book: mission, voice, logo, color, type, social templates and print material. Every piece has to be defensible before it ships.<br>
      <sub>Astro · built on the design system · Storybook specimens and a Compose catalogue of the design system</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://techconf.es"><img src="assets/project-techconf.jpg" alt="TechConf: list of upcoming tech conferences in Spain"></a>
      <h3><a href="https://github.com/npatarino/tech-conferences-spain">TechConf</a></h3>
      Software conferences in Spain, curated by the community: 171 events and 364 editions, with calendar, map and insights.<br>
      <sub>Astro · Markdown + YAML · <a href="https://techconf.es">techconf.es</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/project-chiminea.jpg" alt="Chiminea with sample data: summary of followers and interactions per network, best posts of the month, and the same summary on a phone">
      <h3>Chiminea</h3>
      My own Metricool: one place for the followers, posts and interactions of my Instagram, X, TikTok, LinkedIn and YouTube accounts, collected every day through the official APIs (and a headless browser where there's none). It also carries the agent skills I use to write posts, reels and carousels.<br>
      <sub>TypeScript · Hono · Preact · Postgres · Playwright · built on the design system · runs on my home server · private repo</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/project-digital-wardrobe.jpg" alt="Digital wardrobe web prototype: an outfit on a body next to colour formulas, and the list of garments as flat icons">
      <h3>Digital wardrobe</h3>
      My wardrobe as data: a photo pipeline turns phone pictures of each garment into clean catalogue images, flat icons and tags, and a small app combines outfits within my colour palette.<br>
      <sub>Python · TypeScript · Vite · Playwright · private repo</sub>
    </td>
  </tr>
</table>

### Built by the factory

Android apps where my job is the brief and the review; the factory writes the PRD, the design, the tests and the code. They reach my phone through my own F-Droid repository.

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="assets/project-simple-minesweeper.jpg" alt="Three Simple Minesweeper screens: a Classic game in progress, a hint pointing at a safe cell, and a won board">
      <h4>Simple Minesweeper</h4>
      The minesweeper you never have to guess: every board can be solved by logic alone, and when you're stuck it shows you the deduction you missed. No ads.<br>
      <sub>Kotlin · Compose · 66 factory PRs · private repo</sub>
    </td>
    <td width="33%" valign="top">
      <img src="assets/project-simple-circuit.jpg" alt="Three Simple Circuit screens: a level in progress, a hint explaining why a piece can only turn one way, and a fully lit circuit">
      <h4>Simple Circuit</h4>
      A circuit puzzle where every board has exactly one answer. Hints explain why a piece can only go one way, and difficulty is the kind of reasoning a board needs, not a level number.<br>
      <sub>Kotlin · Compose · 237 factory PRs · offline level playtest · private repo</sub>
    </td>
    <td width="33%" valign="top">
      <img src="assets/project-hey-nico.jpg" alt="Three Hey Nico! screens: message history, a message with formatted text, and the factory office inside the app">
      <h4>Hey Nico!</h4>
      Push notifications from my laptop to my phone: one <code>hey</code> command, a history of messages, urgent ones that ring through Do Not Disturb, and the factory office one tap away.<br>
      <sub>Kotlin · Compose · Firebase Cloud Messaging · 70 factory PRs · private repo</sub>
    </td>
  </tr>
</table>

## How I build with AI

I treat AI agents as part of the team, so they get what any teammate gets: a spec, roles, conventions, a definition of done and someone who reviews the result. These are the pieces, all in daily use.

| Piece | What it does | Where it lives |
|---|---|---|
| **cv-harness** | My multi-agent harness, installed into every repo. Lead, Researcher, Developer and Validator roles, a handoff protocol between sessions, a validator gate before merging, an environment doctor and shared agent skills. | private repo, used by all `cv-*` projects |
| **Android Factory** | A local pipeline that turns a Linear ticket into a merged pull request: one Claude Code agent per phase (haiku for intake, opus for PRDs, design, judging and the merge gate, sonnet for the rest), a deterministic Python orchestrator, `PreToolUse` hooks and a single green build command as the walls, and a risk score that decides whether a human has to look. 373 PRs merged so far across three apps (Simple Minesweeper, Simple Circuit and Hey Nico!). When a ticket needs a different tool, it can be exported to any local AI agent and come back for a review-only round. | private repo |
| **Factory Office** | The factory as a pixel-art office, live: who is working on which ticket, the tool each agent is using right now, handoffs between desks, cost per ticket, and a beacon when something waits on me. Also on my phone, inside the Hey Nico! app. | private repo |
| **A 100% agent-built app** | Sukaro (Android app, web dashboard and Cloud Functions) was written entirely by agents (Claude Code, Cursor and Antigravity) inside a harness I designed for it: ten architecture guides the agents must follow (golden rules, MVI contracts, modularization, data and domain layers, DI, navigation, testing), runbooks for deploying functions, syncing data, reading logs and shipping to Google Play, and OpenSpec skills for every change. My job is the spec, the architecture and the review. | Sukaro |
| **Spec first, then code** | Every change starts as an [OpenSpec](https://github.com/Fission-AI/OpenSpec) proposal (proposal, design, specs, tasks). Agents implement the tasks; the change is archived when it ships. | Sukaro, Chimi Life, design system, shared packages |
| **PRD → plan → agent** | Hey You! was built by a coding agent working milestone by milestone from a product spec and a technical plan, with tests for every reducer and an honest QA report at the end. All 20 commits of the build were co-authored with Claude Code. | [Hey You!](https://github.com/npatarino/hey-you) |
| **Agent skills per repo** | Skills so an agent can start the servers, build, test, format decks or publish a Play Store draft without me explaining it every time. | cv-talks, Sukaro, Chimi Life |
| **One rulebook, every IDE** | A single `AGENTS.md` synced to Claude Code, Cursor, Windsurf and Copilot, with personas (writer, reader, auditor) and specs for the vault's conventions. | Chimi Life |
| **AI inside the product** | reCall4Papers reviews talk proposals with the Claude API. robonico is my personal agent: local LLMs with Ollama, speech-to-text, Gmail triage and a synthetic voice. | [reCall4Papers](https://recall.chimi.pro), robonico |

In numbers, counting only commits that carry an agent co-author tag (not every agent adds one, so this undercounts): 205 of the 266 commits in cv-talks, 143 of 171 in Chimi Life and 184 of 400 in the monorepo the Chimi sites grew out of.

## Tools I run

Small products I build and keep running. The web tools share the design system and are free to use. robonico and PipeWatcher are side projects with no public release yet. All of the code lives in private repos.

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://fonts.chimi.pro"><img src="assets/tool-fonts.jpg" alt="Simple Font Tester library: one card per font family showing the same sample sentence"></a>
      <h4><a href="https://fonts.chimi.pro">Simple Font Tester</a></h4>
      Try typefaces with your own text, compare them side by side and preview them inside the design system recipes.<br>
      <sub>Astro · Preact · opentype.js · <a href="https://fonts.chimi.pro">fonts.chimi.pro</a></sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://recall.chimi.pro"><img src="assets/tool-recall.jpg" alt="reCall4Papers analysing a talk proposal: title verdict, alternatives and length"></a>
      <h4><a href="https://recall.chimi.pro">reCall4Papers</a></h4>
      Paste your talk title and abstract and get a critical review before you send it to a CFP, plus rewrites in seven styles.<br>
      <sub>Astro · Claude API · AI product · <a href="https://recall.chimi.pro">recall.chimi.pro</a></sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://poker.chimi.pro"><img src="assets/tool-poker.jpg" alt="A Simple Scrum Poker room with every vote revealed around the table"></a>
      <h4><a href="https://poker.chimi.pro">Simple Scrum Poker</a></h4>
      Real-time planning poker: blind voting, auto-reveal, divergence rounds and a QR invite. No sign-up.<br>
      <sub>Astro · Preact · Firebase · <a href="https://poker.chimi.pro">poker.chimi.pro</a></sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="https://pdf.chimi.pro"><img src="assets/tool-pdf.jpg" alt="Simple PDF Converter showing three PDF pages converted to images"></a>
      <h4><a href="https://pdf.chimi.pro">Simple PDF Converter</a></h4>
      PDF to images, text or Markdown, plus split and merge. Your files never leave the browser.<br>
      <sub>Astro · Preact · PDF.js · <a href="https://pdf.chimi.pro">pdf.chimi.pro</a></sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://simple-json-diff.chimi.pro"><img src="assets/tool-json-diff.jpg" alt="Simple JSON Diff tree with added, removed, moved and type-changed values"></a>
      <h4><a href="https://simple-json-diff.chimi.pro">Simple JSON Diff</a></h4>
      Compares two JSON documents ignoring key order, spots moved array items and summarises breaking changes.<br>
      <sub>Astro · Preact · <a href="https://simple-json-diff.chimi.pro">simple-json-diff.chimi.pro</a></sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://simple-web-validator.chimi.pro"><img src="assets/tool-web-validator.jpg" alt="Simple Web Validator listing the JSON-LD blocks found on a site"></a>
      <h4><a href="https://simple-web-validator.chimi.pro">Simple Web Validator</a></h4>
      One URL in, and it checks social cards, JSON-LD, sitemap, favicons and headers.<br>
      <sub>Astro · Preact · <a href="https://simple-web-validator.chimi.pro">simple-web-validator.chimi.pro</a></sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="https://radar.chimi.pro"><img src="assets/tool-radar.jpg" alt="Simple Radar Skills chart against Google engineering levels"></a>
      <h4><a href="https://radar.chimi.pro">Simple Radar Skills</a></h4>
      Plot your skills against seven career frameworks (Google, Meta, Spotify…) and export the radar as an image.<br>
      <sub>Astro · Preact · <a href="https://radar.chimi.pro">radar.chimi.pro</a></sub>
    </td>
    <td width="33%" valign="top">
      <img src="assets/project-robonico.jpg" alt="Illustration of robonico: a Telegram bot routing messages to a local LLM, Whisper, Gmail, Google Calendar and ElevenLabs">
      <h4>robonico</h4>
      My personal assistant on Telegram: a local LLM with my context, voice-note transcription, inbox triage, daily schedule and spoken replies.<br>
      <sub>Python · Ollama · faster-whisper · Gmail API · AI product · private repo</sub>
    </td>
    <td width="33%" valign="top">
      <img src="assets/project-pipewatcher.jpg" alt="Three PipeWatcher Android screens with sample data: pipelines list in light and dark, and workflow details">
      <h4>PipeWatcher</h4>
      An Android app to watch CircleCI pipelines from your phone: status, workflows, jobs and step logs, for several projects.<br>
      <sub>Kotlin · Jetpack Compose · Hilt · CircleCI API v2 · private repo</sub>
    </td>
  </tr>
</table>

## Talks

More than ten years on stage: T3chFest, Commit Conf, Codemotion, mDevConf, Greach, DevFests, GDG Latam and meetups. I used to talk about Android architecture. These days it's mostly about growing without burning out.

| Year | Talk | Where |
|---|---|---|
| 2026 | [El mito de la productividad tóxica](https://chimi.pro/charlas/el-mito-de-la-productividad-toxica) <sub>(The myth of toxic productivity)</sub> | T3chFest · Commit Conf · FresON Fest (GDG Aranjuez DevFest) |
| 2025 | [Lo que Dante nunca escribió](https://chimi.pro/charlas/lo-que-dante-nunca-escribio-una-guia-divina-para-documentar-el-infierno-del-codi) <sub>(a divine guide to documenting code hell)</sub> | Codemotion |
| 2025 | [Cuando el ego se disfraza de lógica](https://chimi.pro/charlas/cuando-el-ego-se-disfraza-de-logica) <sub>(When ego dresses up as logic)</sub> | FredCon · Sirviendo Código |
| 2024 | [El programador consciente](https://chimi.pro/charlas/el-programador-consciente) <sub>(The self-aware programmer)</sub> | TofuConf · T3chFest 2025 · Commit Conf 2025 |
| 2024 | [Los siete pecados capitales de mobile](https://chimi.pro/charlas/los-siete-pecados-capitales-de-mobile) <sub>(The seven deadly sins of mobile)</sub> | mDevConf |
| 2023 | [Caballos, trenes e hyperloop de releases](https://chimi.pro/charlas/caballos-trenes-e-hyperloop-de-releases) <sub>(Horses, trains and the release hyperloop)</sub> | Commit Conf |
| 2022 | [El error de hacerte mánager](https://chimi.pro/charlas/el-error-de-hacerte-manager) <sub>(The mistake of becoming a manager)</sub> | LicorcaConf · Commit Conf 2023 |
| 2019 | [The Big Bang Category Theory](https://chimi.pro/charlas/the-big-bang-category-theory) | T3chFest · Commit Conf · Asturias DevFest |
| 2018 | [When Clean Architecture met Kotlin](https://chimi.pro/charlas/when-clean-architecture-met-kotlin) | T3chFest · Greach Conf 2019 |
| 2017 | [Sin refactor no hay paraíso](https://chimi.pro/charlas/sin-refactor-no-hay-paraiso) <sub>(No paradise without refactoring)</sub> | T3chFest |

[All 26 talks since 2013 →](https://chimi.pro/charlas)

## Community

- **Chimichurri Code** (2020 – today): podcast, newsletter and community for Spanish-speaking engineers moving from senior to Staff+.
- **[rockndroid](https://github.com/rockndroid)** (since 2018): I co-organize the Android community in Madrid, formerly the Madrid Android Developer Group.
- **droidcon Madrid 2019**: part of the organizing team; I opened the event with [“Welcome to #dcMadrid19”](https://chimi.pro/charlas/welcome-to-dcmadrid19).
- **MC** of track 4 at Codemotion. [Why being an MC isn't just introducing speakers](https://chimi.pro/blog/2026-04-codemotion-mc) <sub>(in Spanish)</sub>.

## Podcast · Chimichurri Code

Conversations in Spanish with people who build digital products: what their day-to-day looks like, what keeps them up at night and what working as a team means to them. Five seasons and 43 episodes, with guests from Google, Spotify, Twitter, Cabify, Glovo, Thoughtworks, eDreams and more.

[Spotify](https://podcasters.spotify.com/pod/show/chimichurri) · [YouTube](https://youtube.com/@chimichurricode) · [All episodes](https://chimi.pro/podcast) · Start here: [“Who's who: tech leads”](https://chimi.pro/podcast/3x1-quien-es-quien-tech-leads)

## Writing

In **[La Chimichurrería](https://www.chimichurreria.com/)**, my newsletter, and on [chimi.pro](https://chimi.pro/archivo). <sub>(in Spanish)</sub>

<!-- BLOG-POST-LIST:START -->
- [Ser MC no va solo de presentar speakers](https://chimi.pro/blog/2026-04-codemotion-mc) · Apr 2026
- [¡Un aplauso para el asador!](https://chimi.pro/blog/2024-05-un-aplauso-para-el-asador) · May 2024
- [01. Empezamos mal.](https://chimi.pro/blog/2024-05-kodak-momento-perfecto) · May 2024
<!-- BLOG-POST-LIST:END -->

## What I work with

- **Mobile:** Android, iOS/Swift, Kotlin (MVI), Java, React Native, TypeScript.
- **Engineering:** mobile architecture, modularization, testing, CI/CD, release trains, feature flags and OTA updates.
- **Leadership:** design docs, RFCs and ADRs, system design, feedback, mentoring, senior/staff interview panels.
- **AI:** coding agents (Claude Code, Cursor), spec-driven development with OpenSpec, multi-agent harnesses and agent skills, autonomous agent pipelines from ticket to PR, Claude API, local LLMs with Ollama, RAG.
- **Quality and data:** accessibility (Axe), app metrics, crash-free rate, Sentry and Datadog.
- **Languages:** native Spanish, professional English.

## Let's talk

For a talk at your event, mentoring or just to say hi: [chimi.pro/contacto](https://chimi.pro/contacto) or [hola@chimi.pro](mailto:hola@chimi.pro).

[LinkedIn](https://linkedin.com/in/npatarino) · [X / Twitter](https://twitter.com/npatarino) · [Bluesky](https://bsky.app/profile/npatarino.bsky.social) · [YouTube](https://youtube.com/@chimichurricode) · [Instagram](https://www.instagram.com/npatarino)

<sub>“From executing work to creating leverage.”</sub>
