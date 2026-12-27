<div align="center">

<img src="docs/images/landing.jpg" alt="COSMO landing page: an astronaut floating above Earth with a hologram projected from the wrist, next to Cosmo the robot companion" width="100%">

# COSMO

**A voice-first AI health companion for astronauts, built for the moments when Earth can't answer.**

[![Live demo](https://img.shields.io/badge/live%20demo-cosmo--health.vercel.app-5ee6ff?style=flat-square)](https://cosmo-health.vercel.app)
[![CI](https://img.shields.io/github/actions/workflow/status/Ahmed-mahd/NASA-space-apps--Cosmo/ci.yml?branch=main&style=flat-square&label=build%20%26%20tests)](https://github.com/Ahmed-mahd/NASA-space-apps--Cosmo/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![NASA Space Apps Cairo 2026](https://img.shields.io/badge/NASA%20Space%20Apps-Cairo%202026-0b3d91?style=flat-square)](https://www.spaceappschallenge.org/)

[**Open the live demo**](https://cosmo-health.vercel.app) · [How it works](#how-it-works) · [Data sources](docs/DATA_SOURCES.md) · [Run it locally](#run-it-locally)

</div>

---

## The problem

On a long mission, astronauts carry much of the responsibility for spotting changes in their own health. Near Mars, a message to the flight surgeons on Earth can take up to about 20 minutes each way, and there are stretches with no link at all. A dashboard full of numbers doesn't tell a tired astronaut what to do next.

## What Cosmo does

Cosmo lives in the astronaut's glove and projects a hologram screen at the wrist. A band and a smart shirt stream readings to it. Cosmo:

- **Learns one person's normal.** It keeps a personal baseline for every vital and flags what is unusual *for this astronaut*, not just outside a textbook range.
- **Speaks first.** When oxygen starts drifting, Cosmo checks in before anyone asks, with a simple forecast of where the trend is heading.
- **Talks you through it.** Approved next steps, one at a time, by voice. Questions become yes or no when the astronaut is alone and struggling.
- **Brings in a crewmate.** During a major alert it asks whether anyone is nearby and coaches them directly, for example through a guided kidney ultrasound.
- **Cares about the mind too.** Voice check-ins, mood weather, a joke break, NASA space trivia, box breathing, an "Earth window" and a voice journal. The humor switches off when things get serious.
- **Keeps working without Earth.** Records queue during a communication blackout and sync with a report for the flight surgeon when the link returns.
- **Shows its reasoning.** Every alert has a "Why did Cosmo say that?" panel with the rule, the readings and the NASA source.

<table>
  <tr>
    <td width="50%"><img src="docs/images/body-map.jpg" alt="Holographic body map with live vitals on the left and Cosmo's status, conditions and next steps on the right"><br><sub><b>Body map.</b> Tap a region for its NASA risk brief.</sub></td>
    <td width="50%"><img src="docs/images/alert.jpg" alt="Major alert: blood oxygen is low, the lungs glow red, and Cosmo lists five approved steps"><br><sub><b>Major alert.</b> Oxygen below this astronaut's normal; approved steps, one at a time.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/vitals.jpg" alt="Vitals view: eight live tiles and a five-minute blood oxygen chart with the personal baseline band"><br><sub><b>Vitals.</b> Replayed research recordings against the personal baseline.</sub></td>
    <td width="50%"><img src="docs/images/mind.jpg" alt="Mind deck: voice check-in, mood weather for the last seven days, and wellbeing activities"><br><sub><b>Mind deck.</b> Built on NASA's behavioral-health countermeasures.</sub></td>
  </tr>
</table>

## Try it

1. Open **[cosmo-health.vercel.app](https://cosmo-health.vercel.app)** in **Chrome** on a computer (voice needs Chrome's speech recognition).
2. Press **Open the wrist screen**, allow the microphone, and turn on **Hey Cosmo**.
3. Say things like *"Hey Cosmo, I've got a headache"*, *"Hey Cosmo, I feel lonely"* or *"Hey Cosmo, tell me a joke."*
4. Press **Demo** to watch a scripted conversation, or press **Shift + P** for presenter controls: switch scenarios (mild hypoxia, worsening hypoxia, flank pain, stress spike), speed up time, or type what the astronaut says.

## How it works

Cosmo is built in three layers, and information only flows one way. The language model never chooses a medical action, and learning never changes a protocol.

```mermaid
flowchart LR
    S["<b>Sensors</b><br/>band + smart shirt<br/><i>replayed research data</i>"] --> L["<b>Learning layer</b><br/>personal baseline<br/>deviation scores<br/>memory of what helped"]
    L --> R["<b>Rules layer</b><br/>versioned IF–THEN rules<br/>severity + approved steps<br/>each rule cites NASA"]
    R --> V["<b>Voice layer</b><br/>on-board dialogue manager<br/>language model only rewords<br/>or chats"]
    V --> A(("Astronaut<br/>+ crewmate"))
    A -. "speech" .-> V
```

| Layer | What it decides | Can it change itself? | Code |
|---|---|---|---|
| **Learning** | How far each reading is from this astronaut's normal | Yes, with every reading. It pauses when a vital drifts toward concern, so a slow problem can't become "normal" | [`baseline.ts`](src/lib/baseline.ts), [`memory.ts`](src/lib/memory.ts) |
| **Rules** | Severity (normal, minor, major) and the next approved steps | No. Eleven rules, each with an ID and a NASA source | [`conditions.ts`](src/lib/conditions.ts) |
| **Voice** | The words Cosmo says, and what the astronaut meant | No | [`brain.ts`](src/lib/brain.ts), [`agent.ts`](src/lib/agent.ts), [`voice.ts`](src/lib/voice.ts) |

**The loop:** try an approved step, observe the new readings and the astronaut's answer, reassess, repeat.

**Who answers each turn.** The on-board dialogue manager always runs first and works with no network. Emergencies, crisis support, yes-or-no flows and guided procedures are answered word for word by the rules. Readings and health advice can be reworded by the language model, with every number checked on the server. Only open conversation is led by the model. Any reply that names a drug or dose is discarded.

**Local model ready.** The model adapter speaks the OpenAI-compatible chat format, so the same code runs against a hosted model for the demo or a local model such as Qwen through Ollama on the spacecraft's computer.

More detail in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Data and sources

Every health fact on screen links to where it came from.

- **NASA Human Research Program:** the five hazards of human spaceflight, all 17 human health risks (each risk page drives a body-map region and its approved countermeasures), and ongoing research such as ARCHeR, Standard Measures and Tempus Pro.
- **NASA Open Science Data Repository:** OSD-575, the SpaceX Inspiration4 crew's comprehensive metabolic panel, shown in the Labs view.
- **Canadian Space Agency:** radiation monitoring on the ISS and why space research matters on Earth.
- **PhysioNet recordings:** MMASH (heart rate, HRV, activity and sleep from a healthy adult) and BIDMC (blood oxygen and breathing rate), replayed as if the band and shirt were streaming live.

Full list with licenses and citations: [docs/DATA_SOURCES.md](docs/DATA_SOURCES.md).

## Tech stack

[Next.js](https://nextjs.org) (App Router) · React · TypeScript · [Three.js](https://threejs.org) via React Three Fiber · Recharts · Tailwind CSS · Web Speech API · deployed on [Vercel](https://vercel.com)

## Run it locally

You need Node.js 20 or newer.

```bash
git clone https://github.com/Ahmed-mahd/NASA-space-apps--Cosmo.git
cd NASA-space-apps--Cosmo
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in Chrome.

Cosmo runs fully without a language model, using its on-board replies. To turn on the AI conversation, create a `.env.local` file with **one** of these:

```bash
GEMINI_API_KEY=...        # Google Gemini
GROQ_API_KEY=...          # Groq
OPENROUTER_API_KEY=...    # OpenRouter
# or any OpenAI-compatible endpoint, e.g. a local Qwen model in Ollama:
COSMO_MODEL_BASE_URL=http://localhost:11434/v1
COSMO_MODEL_API_KEY=ollama
COSMO_MODEL_NAME=qwen2.5
```

| Command | What it does |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Production build |
| `npm test` | Run the 210 conversation and rules tests |
| `npm run lint` | Lint the code |

See [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) for the project layout, the data scripts and tips for debugging voice.

## Project structure

```
src/
  app/            Pages (/ landing, /cosmo device) and the /api/cosmo model route
  components/     Landing scene, device screen, holographic body, voice orb, Mind deck
  lib/            The three layers: stream, baseline, conditions, brain, agent, voice, memory
  data/           NASA knowledge base, body regions, Mind content, replay clips
scripts/          Cut the research data into clips, bake the 3D body, run tests
docs/             Architecture, data sources, development guide, hackathon plan
```

## Team

Built in 24 hours for **NASA Space Apps Challenge 2026, Cairo**, for the challenge on health monitoring for astronauts on long-duration missions.

| Name | Role |
|---|---|
| Ahmed Mahmoud ([@Ahmed-mahd](https://github.com/Ahmed-mahd)) | Team leader |
| Najwa Hassan | Team member |
| Jana Ahmed | Team member |
| Alleyeldin Tamer | Team member |
| Mark George | Team member |
| Ahmed Hamdy | Team member |

## Important notes

> [!WARNING]
> **Cosmo is a concept demonstration, not a medical device.** Vital signs are replayed from public research recordings or simulated, and scenarios are scripted. The rules are **example protocols that need review by a medical professional**: they use widely published adult reference ranges and never name a drug or dose. Don't use Cosmo to make health decisions.

**AI use.** The team built Cosmo with the help of AI coding assistants (Claude). The live demo uses a hosted language model for open conversation.

## License

The code is released under the [MIT License](LICENSE). The research data clips in `src/data/clips/` and the 3D body mesh keep their own licenses; see [docs/DATA_SOURCES.md](docs/DATA_SOURCES.md#licenses).
