# Development guide

## Setup

```bash
git clone https://github.com/Ahmed-mahd/NASA-space-apps--Cosmo.git
cd NASA-space-apps--Cosmo
npm install
npm run dev          # http://localhost:3000
```

Use Chrome for anything involving voice. This project uses a recent Next.js version with breaking changes; check the guides in `node_modules/next/dist/docs/` before relying on an older API (see [`AGENTS.md`](../AGENTS.md)).

## Environment variables

Put these in `.env.local` locally (git ignores it) and in **Vercel → Project → Settings → Environment Variables** for the live site. All are optional; without them Cosmo uses its on-board replies.

| Variable | Use |
|---|---|
| `OPENROUTER_API_KEY` | OpenRouter, tried first |
| `GEMINI_API_KEY` | Google Gemini |
| `GROQ_API_KEY` | Groq |
| `COSMO_MODEL_BASE_URL`, `COSMO_MODEL_API_KEY` | Any OpenAI-compatible endpoint, e.g. Ollama at `http://localhost:11434/v1` |
| `COSMO_MODEL_NAME` | Optional model ID. Never put a key here; it is ignored. |

Never commit a key. Errors from the model route appear in the browser console as `[cosmo-agent]`.

## Project layout

```
src/
  app/
    page.tsx                 Landing (space scene → zoom into the wrist device)
    cosmo/page.tsx           Device screen directly
    api/cosmo/route.ts       Language-model route (OpenAI-compatible)
  components/
    Experience.tsx           One continuous landing → device experience
    landing/                 Space scene, procedural Earth, astronaut rig
    device/                  Device OS, holographic body, voice orb and panel, Mind deck, scan card, views
    cosmo/                   Vital tiles, trend chart, other indicators
  lib/
    stream.ts                Sensor replay and scenario phases
    baseline.ts              Personal baseline and deviation scores
    watch.ts                 Proactive check-ins and forecasts
    conditions.ts            Rules: severity and approved steps
    brain.ts                 On-board dialogue manager
    agent.ts                 Who answers each turn
    voice.ts, wake.ts        Speech in and out, "Hey Cosmo"
    memory.ts                What Cosmo remembers about the astronaut
    useVitals.ts, useConversation.ts, vitals.ts
  data/
    nasa.ts                  Knowledge base from NASA and CSA, with sources
    regions.ts               Body-map regions
    mind.ts                  Jokes, trivia and calm scripts
    clips/                   Replay clips cut from the research data
scripts/
  cut-clips.mjs              Raw research downloads → src/data/clips
  bake-body.mjs              MakeHuman mesh → public/models/body.bin
  prepare-models.mjs         Figma SVG exports → landing assets
  test.mjs                   Test runner
```

## Tests

```bash
npm test            # all *.test.ts files
npm test -- brain   # only files whose path contains "brain"
```

Tests use Node's built-in test runner, with `jiti` compiling TypeScript on the fly. [`src/lib/brain.test.ts`](../src/lib/brain.test.ts) runs voice-command scenarios through the rules layer and the brain together, the same way the device screen does.

GitHub Actions runs lint, tests and a production build on every push and pull request.

## Presenter controls

On the device screen, **Shift + P** opens presenter controls:

- **Scenario:** normal day, mild hypoxia, worsening hypoxia, flank pain, stress spike
- **Speed:** 1×, 5×, 20×, or pause
- **Say as the astronaut:** type a line as if it were heard, for when the microphone fails

## Debugging voice

- Chrome lets only **one tab** run speech recognition. Two Cosmo tabs cancel each other in an "aborted" loop; close the other tab.
- In development every recognizer event is logged as `[cosmo-voice]`. In production, set `localStorage` key `cosmo.debug` to `"1"`.
- `window.__cosmoVoice.hear(text)` feeds words as if they were heard.
- `window.__cosmoVoice.say(text, { pauses: { wordIndex: ms } })` streams words the way Chrome does, to test turn-taking.
- Playing speech through the laptop speakers won't test the mic, because echo cancellation removes it. Test with a real voice.

## Rebuilding the data clips

The raw downloads stay out of git (`/data/` is ignored). To regenerate the clips:

1. Download into `data/`:
   - `MMASH.zip` from [PhysioNet](https://physionet.org/content/mmash/1.0.0/), unzipped so that `data/mmash/DataPaper/user_22/` exists
   - `bidmc_01_Numerics.csv` to `bidmc_05_Numerics.csv` from [PhysioNet](https://physionet.org/files/bidmc/1.0.0/bidmc_csv/)
   - `LSDS-8_Comprehensive_Metabolic_Panel_CMP.upload_SUBMITTED.csv` from [OSD-575](https://osdr.nasa.gov/bio/repo/data/studies/OSD-575) into `data/osd/`
2. Run `node scripts/cut-clips.mjs data`.

To rebake the 3D body, put the MakeHuman `base.obj` and target files in `data/makehuman/` and run `node scripts/bake-body.mjs data/makehuman`.

## Deployment

The live site deploys from `main` on Vercel. Every pull request gets a preview deployment.
