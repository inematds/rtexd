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

## The common flow

All of them follow the same line. What changes is the input, the format and which gates each one has.

```mermaid
flowchart LR
  subgraph E[Input]
    T[Nei's topic or thesis]
    R[Reference video]
    P[Project, link or news]
    N[Niche channels on YouTube]
    C[Weather data]
  end
  T --> RD[rtexd: spoken lines only]
  T --> RO
  R --> RO
  P --> RO
  N --> RO
  C --> RO
  RD -. lines ready .-> RO
  RO[1. Research and script] --> V[2. Automatic validator]
  V --> CR[3. Critic with score]
  CR --> OK[4. Nei's OK]
  OK --> AV[5. Avatar or voice]
  AV --> MT[6. Editing and render]
  MT --> QA[7. Technical QA]
  QA --> RV[8. Independent reviewer]
  RV --> EN[9. Delivery: v3, channel queue, social networks]
```

Stages 2, 3, 7 and 8 are the **reviews** (their own section below). Not every system has all of them.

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
