# rtexd: direct reel scripting, Nei's way

[![Map of INEMA videos](guia/assets/banner-en.jpg)](https://inematds.github.io/rtexd/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

rtexd is a **scripting** skill, not a video engine. It takes a topic or an opinion from Nei and writes the spoken lines of a reel that a layperson understands on the first listen, following a three-beat logic:

1. **The news**: what was launched and what it lets you do (someone who has never heard of it understands before the criticism).
2. **The concrete problem**: why it looks attractive, the turn, and the consequence in the viewer's life (cause → effect).
3. **The practical way out**: what the person can do and a next step, closing with the stance or the question.

It was born on 29/11/2026, from a criticism by Nei: a script about the Claude apps turned into a technical list. The criticism, the original lines and the approved text are in [references/estilo-nei.md](references/estilo-nei.md) (in Portuguese). The rules are in [SKILL.md](SKILL.md) (in Portuguese).

This repository also holds the **map of INEMA's video systems**: what each one does, its stages and where the reviews come in (below).

## 📖 User guide

Full guide (the map of the 8 systems, with the animated flow of each one and the checks): **https://inematds.github.io/rtexd/guia/en/**

🎬 Video: it goes into the guide when the explainer is published.

## Getting started

Open Claude Code or Codex in a folder of yours and paste:

> Read the repository https://github.com/inematds/rtexd (the README.en.md, the SKILL.md and the references folder). Then ask me which video I want to make, what I have in hand (idea, opinion, link, project, reference video) and whether I want one video at a time or one every day. Tell me, in plain language, which of the eight systems on the map fits, which stages it has and which checks the video will go through. If I only want the spoken lines, write them now following rtexd's SKILL.md: the news, the concrete problem in my life and the practical way out, separating opinion from fact. Do not install or change anything on my computer before I say yes.

Where to download: there is no installer. The repository is https://github.com/inematds/rtexd.

## How much it costs

The guide, the map and rtexd are free. To write the script, you need a Claude or ChatGPT subscription, and usage counts against your plan's limit. Video is optional: six of the eight systems use HeyGen, paid separately. Check the prices on the official websites.

- **🧠 AI:** Reads the map, recommends the system, writes the script, checks the facts and reviews the clarity. All of this counts against your plan's limit.
- **⚙️ Software, no AI:** rtexd doesn't come with a program: it's just text files with rules. Downloading the folder and reading the guide doesn't use any AI.
- **🔌 External service:** rtexd doesn't call any. If you want video with an avatar, HeyGen is an external service and uses credits.

## What’s in the kit

This kit helps you choose which of the eight video systems of INEMA fits your idea and write the speech for a short video that a layperson gets the first time. Here’s what you get:

**What your AI uses to recommend the system and write**

- **[Map of the eight video systems](README.en.md)**: shows what goes into and comes out of each system, the stages and the checks; your AI reads it and tells you which one fits your video.
- **[Speech recipe (in Portuguese)](SKILL.md)**: guides the AI to tell what's new, what the problem is in the person's life and the practical way out, in a conversational tone.
- **[Check rules (in Portuguese)](SKILL.md)**: tells the AI to keep opinion apart from fact, look for an official source and review clarity; whatever still needs confirming becomes a pending item.

**What comes with it**

- **[Real style example (in Portuguese)](references/estilo-nei.md)**: shows a criticized text, the original speech and the accepted version, with a note on what to fix before publishing.
- **[Guidance for turning it into video (in Portuguese)](SKILL.md)**: explains how to take the speech to another video system, without forcing changes to the text; the kit doesn't make the video.

---

## Technical installation

- Prerequisite: Claude Code or Codex. rtexd is text only (`SKILL.md` + `references/`), with no dependencies.
- Install as a skill in Claude Code: `git clone https://github.com/inematds/rtexd ~/projetos/rtexd && ln -s ~/projetos/rtexd ~/.claude/skills/rtexd`.
- Use: `/rtexd <tema>`.
- Test: there is no test suite; the check is the clarity review and the fact review described in `SKILL.md`.

## Where it lives and how it is loaded

- Project: `~/projetos/rtexd` (repo `inematds/rtexd`). The whole folder is the skill (`SKILL.md` at the root).
- Claude Code: `~/.claude/skills/rtexd` → link to this folder.
- v3 bot: `~/projetos/openpcbotv3/skills/rtexd` → link to this folder. The catalog accepts links since v3 3.44.25. A change here only shows up in the bot after the service restarts.

## The process, from start to finish

🧠 = session with Nei · ⚙️ = script · 🤖 = `claude -p`

| # | Step | Command / what happens | Who |
|---|---|---|---|
| 1 | Request | `/rtexd <tema>` in Claude Code, or `use a skill rtexd: <tema>` in v3 | 🧠 |
| 2 | Reading | The agent reads `SKILL.md` and `references/estilo-nei.md` | 🧠 |
| 3 | Spoken lines | Writes the lines: news → concrete problem → practical way out → stance or question | 🧠 |
| 4 | Fact check | Separates opinion from fact. Price, plan and offline operation are checked against an official source, and anything missing becomes a pending item | 🧠 |
| 5 | Clarity review | The person needs to be able to answer: what was launched, what is the problem for me, what do I do | 🧠 |
| 6 | Delivery | Script in `~/projetos/output/rtexd-<tema>/roteiro.txt`. rtexd stops here if the request is for text only | 🧠 |
| 7 | Video (optional) | The lines go into an engine that already exists: explicavideos v2 (default), or r7ex/rtex when that is the requested format | 🧠 ⚙️ |

---

# Map of INEMA's video systems

## The eight, side by side

| System | What it is | Input | Output | Avatar | Who triggers it |
|---|---|---|---|---|---|
| **rtexd** | Script only: news → problem → way out | Topic or opinion | Text of the spoken lines | None (the video comes from another engine) | Nei |
| **r7ex** | Viral reel in 7 trigger stages, TV newscast finish | Strong thesis | 9:16, 40–50 s | Real Nei (HeyGen) | Nei (session or `/r7ex` in inemaccbot) |
| **rtex** | "N pieces" reel: hook, proof, problem, the steps of the method, caveat, maxim, opinion question | Topic with a method | 9:16, 60–90 s | Real Nei (HeyGen) | Nei (session or `/rtex`) |
| **rtexjp** | The rtex skeleton, illustrated in navy blue, local and free | Topic → `roteiro.json` | 9:16 | Illustrated Nei + local voice | Nei (session or `/rtexjp`) |
| **refazvideo** | Remakes a third-party video as your own explainer, without citing the source | Subject + reference URL | Explainer with the reference's screens | Real Nei (HeyGen) | Nei (session) |
| **explicavideos** | Explainer video about a project, guide or news item, with real material and chapters | Source, project or link | 16:9 and/or 9:16, including long form | Real Nei (HeyGen) | Nei (session or `/explicavideo`) and radar-oportunidades |
| **radar-viral** | 5 niche radars (finance, health, law, accounting, soccer): what the biggest channels said, with source | Videos from the niche's channels | 1 9:16 video per day per niche; long 16:9 on the weekend | Real Nei (HeyGen); if it fails, photo + local voice | Timer, on its own |
| **eventosextremos** | Weather alert in "situation room" style: 3D map with real data and the source on screen | INMET, satellite, Open-Meteo, videos of the day | Short 9:16 (lives10 + Instagram/TikTok) | Real Nei (HeyGen); if it fails, map-only version | Timer, 6 rounds per day |

Repositories: [r7ex](https://github.com/inematds/r7ex) · [rtex](https://github.com/inematds/rtex) · [rtexjp](https://github.com/inematds/rtexjp) · [refazvideo](https://github.com/inematds/refazvideo) · [explicavideos](https://github.com/inematds/explicavideos) · radar-viral = [finviral](https://github.com/inematds/finviral), [saudeviral](https://github.com/inematds/saudeviral), [advviral](https://github.com/inematds/advviral), [contaviral](https://github.com/inematds/contaviral), [futviral](https://github.com/inematds/futviral) (the `radar-viral` orchestrator is local) · [eventosextremospub](https://github.com/inematds/eventosextremospub).

## The common flow: 8 phases

All of them follow the same 8 phases. What changes is the input, the format, and which checks each one has. The dashed loop is the retry; every retry has a limit.

```mermaid
flowchart TD
  E["1. The input<br/>topic, link, video or the clock"] --> F["2. The speech<br/>research and script"]
  F --> C["3. Checks before spending<br/>validator and critic"]
  C -- "rejected: fix (up to 3)" --> F
  C --> A["4. The avatar<br/>HeyGen studio or local voice"]
  A --> V["5. The wait and the watcher<br/>timer every 5 min; continua"]
  V --> M["6. The edit<br/>images, captions, sound, render"]
  M --> Q{"7. Passed the<br/>final check?"}
  Q -- "No" --> R["Logs the failure<br/>fixes and edits again"]
  R -.-> M
  R -- "over the limit" --> L["Stops and alerts on v3<br/>(--retomar)"]
  Q -- "Yes" --> P["8. Channel queue and networks<br/>YouTube, INEMA.FREE, Instagram/TikTok"]
  P --> H["History and scores<br/>revisor-nota, FALHAS, lessons"]
```

### Where the retries are

| Phase | Who retries | How many times | Over the limit |
|---|---|---|---|
| 3 | Brief validator (`checar`) | up to 3 fixes | the request stops in the bot |
| 3 | Critic (`producao/rodadas_critico.py`, `TETO_RODADAS = 3`) | up to 3 rounds | goes on with the best unblocked version (`saida: sugestao`) or stops |
| 5 | Avatar download (explicavideos, `bot/avatar.sh`) | 4, with 5 min between them | the `avatar` phase fails |
| 5 | Avatar wait (r7ex, `TETO_AVATAR_H = 6`) | checks every 5 min | 6 h → `parado` + alert on v3 |
| 5 | `continua` watcher (`~/projetos/wifi/continua`) | 2 per step; waits up to 8 h | 🟥 FALHOU on v3 |
| 6 | Edit (r7ex `producao.py`, `TENTATIVAS, ESPERA_S = 2, 600`) | 2, with 10 and 20 min | `parado` + alert |
| 6 | Strict build (explicavideos) | up to 5 | the `visual` phase fails |
| 7 | Reviewer that errored (r7ex) | up to 3 | `parado`; a rejection stops it right away |
| 7 | Viral QA (explicavideos, `bot/entrega.sh`) | from the 3rd on, score ≥ 6 publishes | publishes and sends 🔵 to v3 |
| 8 | Channel queue (`fila/fila.py`, `MAX_TENTATIVAS = 2`) | 2 | item goes to `erro` |

In inemaccbot each phase has `max_tentativas: 1`: the bot doesn't repeat whole phases, the retries stay inside the steps above. `parado` only clears with `producao.py --retomar <pasta>`.

## The two bots

**inemaccbot** (`~/projetos/inemaccbot`): gets `/r7ex`, `/rtex`, `/rtexjp`, `/explicavideo` and runs the phases in each repo's `flow.json`.

```mermaid
flowchart TD
  T["Request on Telegram<br/>/r7ex, /rtex, /rtexjp, /explicavideo"] --> AU["Authorized chat only<br/>(ALLOWED_CHAT_IDS)"]
  AU --> FL["Becomes a flow<br/>flow.json phases, state in SQLite"]
  FL --> FI["Brief phase: claude -p<br/>script, validator, critic"]
  FI --> PR["Production phase: timer<br/>avatar, wait, edit, reviewer"]
  PR --> Q{"Passed the<br/>checks?"}
  Q -- "No" --> R["Retries<br/>inside the step"]
  R -.-> FI
  R -- "limit" --> L["❌ failed at phase X<br/>the flow stops"]
  Q -- "Yes" --> EN["Video on v3<br/>and channel queue"]
  EN --> TE["Done in the chat"]
  TE --> H["History: revisor-nota,<br/>producao.log, database"]
```

**openpcbotv3** (`~/projetos/openpcbotv3`, 3.44.25): chats, receives the finished videos and the alerts from all systems.

```mermaid
flowchart TD
  M["Telegram message<br/>(dashboard, HTTP or cron)"] --> FQ["Conversation queue<br/>cancels, merges or splits"]
  FQ --> RO["Router (local model)<br/>direct or agent"]
  RO --> MO["Engine and effort<br/>config/agentes-ia.yaml"]
  MO --> AG["Agent: claude -p or codex<br/>with skills"]
  AG --> Q{"Declared<br/>RESULT?"}
  Q -- "No" --> R["Repeats once<br/>only if a hook blocked"]
  R -.-> AG
  R -- "limit" --> L["❌ Job failed<br/>in the chat"]
  Q -- "Yes" --> EN["Reply in the<br/>source chat"]
  EN --> H["History and learning<br/>memory and vault"]
```

v3 has no critic or reviewer of its own: the checks live in the video systems.

## The stages of each one

**rtexd** (7 steps): request → reads the skill → writes the spoken lines → fact check → clarity review → delivers the text → (if a video is requested) passes the lines to an engine.

**r7ex** (12 steps): request → research on facts and on hooks that work for the topic → brief (hook, 7 parts, panels) → brief validator → viral critic → avatar OK and entry into production → submission to the HeyGen studio → waits for the avatar → editing (Codex cover, images, screenshots, pacing, render, QA) → reviewer → delivery to v3 and the queue → the timer publishes to the channel.

**rtex** (15 steps): request → research and dated sources → script (`roteiro.json`) → validator → critic → avatar OK → studio → real screenshots → shocking cover → preview without avatar (optional) → avatar and pacing → scene and render → QA → independent reviewer → delivery (v3 + queue); comments do not require a reply.

**rtexjp** (14 steps): topic → script → validator → script approval → illustrated avatar poses (once) → missing drawings → real screenshot of the source → local voice + word-level timings → scene → preview → render → mixing → QA + beauty gate → reviewer → publish (v3 + queue).

**refazvideo** (12 steps): downloads and transcribes the reference → watches the video as frame sheets → takes the screenshots → script → storyboard for Nei ("go ahead") → configures explicavideos → avatar in the studio → render v1 (syncs the speech) → visual v2 → strict render v2 → checks the frame sheet → delivery (v3 and/or YouTube).

**explicavideos** (through the bot, 4 phases): B1 understands the request, gathers the material, writes the opening call and the plan → B2 gates for the plan and the opening call → B3 visuals that carry out the plan + visual gate → B4 render per format, sound, viral QA and publishing. Through a session: source → script → avatar with OK → render v1 → visual v2 → final render → languages.

**radar-viral** (6 steps per niche): local collection and transcription of the niche's videos → `claude -p` writes the base with literal excerpts, script and caption → validator (`checar.py`) → avatar in the studio (or photo + local voice) → stage render with the source in every scene → delivery to the x3 queue, which publishes at the channel's scheduled time. On the weekend the long 16:9 also comes out.

**eventosextremos** (10 steps): timer fires the round → collection from the source (INMET, satellite, forecast or videos of the day) → `claude -p` writes the script, scene and map-only version → tone gates → avatar (or the map version stays) → YouTube lives10 → v3 → Instagram + TikTok (only with avatar) → git → cleanup of videos older than 10 days.

## Reviews, validations and critics (the separate stage)

There are four types of check, at different moments. The rule that applies to all of them: **whoever writes does not review**, and what blocks is different from what only suggests.

| Type | When | Who does it | What it looks at | Blocks? |
|---|---|---|---|---|
| **Validator** | Right after the script, before spending an avatar | Script (zero tokens) | Fixed rules of the format: length, hook, source, banned words, CTA | Yes. If it fails, it goes back to the script |
| **Critic** | After the validator, still before the avatar | AI (`claude -p`) with a score per block | Whether the script holds attention: strength of the hook, of the thesis, of each part | Yes, by minimum score, up to 3 rounds; after that it goes out marked as a suggestion |
| **Technical QA** | After the render | Script + frame sheet | Blank screen, frozen video, cut-off text, sound, duration | Yes |
| **Independent reviewer** | At the end, before delivery | A fresh AI (never the one that wrote it) or Nei | The finished video as a viewer: would they stop scrolling? do they understand? | Approves, approves with a suggestion or stops with the reason |

Where each system has each one:

| System | Validator | Critic | Nei's OK | Technical QA | Reviewer |
|---|---|---|---|---|---|
| **rtexd** | — | — | Optional | — | Clarity review + fact check, separate |
| **r7ex** | `checar`: 7 parts, 620–900 characters, valid hook, headline ≤ 6 words | Score per part: hook ≥ 8, average ≥ 7.5 | `APROVADO_HEYGEN` (`/r7ex` already counts) | Frame sheet during editing | Visual reviewer: approves, approves with a suggestion or stops |
| **rtex** | `checar`: hook, proof ≤ 20 s, "it's not your fault", a single topic | Thesis ≥ 8, average ≥ 7.2, no block < 6 | `APROVADO_HEYGEN` (`/rtex` already counts) | `qa` + 16-frame sheet | Independent reviewer with the sheet + `qa.json` |
| **rtexjp** | `checar` | — | Script approval (in the session) | `qa` + beauty gate + contact sheet | `claude -p` with a 0–10 score for "would they stop scrolling?" |
| **refazvideo** | Strict render v2 | — | Storyboard: "go ahead" | 11-frame sheet (someone else's face, cut-off text) | — |
| **explicavideos** | Gates for the plan, the opening call and the visuals | Opening call critic (blocking since 28/11); the hook critic is still in shadow mode | `/explicavideo` counts as OK | `qa_tecnico` (blank, frozen or shaky screen) | `qa_viral`: 3 readings of the appeal in the first 3 seconds, rejects |
| **radar-viral** | `checar.py`: every excerpt exists in the transcript, numbers written out in words, CTA, "not a recommendation"; fails twice → it does not go out | — | — (automatic) | — | — |
| **eventosextremos** | Tone gates: "you", no "follow the channel", no word for death, < 3 min | — | — (automatic) | — | — |

What the table shows: the engines driven by Nei's request (r7ex, rtex, rtexjp, explicavideos) have all four layers. The automatic ones (radar-viral, eventosextremos) rely on the validator and the source on screen. Every reviewer rejection, and every criticism from Nei, is recorded in `~/projetos/wifi/revisor-falhas.md` by `revisor-nota.py`.
