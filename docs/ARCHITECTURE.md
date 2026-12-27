# Architecture

Cosmo is a Next.js web app that simulates a health device worn by an astronaut. Everything a real device would do on board runs in the browser. The only server code is one route that talks to a language model, and Cosmo keeps working when that route is unavailable.

## Design rules

1. **Information flows one way:** sensors → learning → rules → voice.
2. **The language model never chooses a medical action.** It can reword what the rules decided, or chat about anything non-medical.
3. **Learning never changes a protocol.** The baseline adapts to the person; the rules only change when someone edits the rule file.
4. **Every medical sentence has a source.** Each rule carries an ID and links to the NASA Human Research Program risk page it comes from.
5. **Simulated data is labeled simulated** on screen.

## The layers

### 1. Sensors (demo replay)

[`src/lib/stream.ts`](../src/lib/stream.ts) replays research recordings as if the band and shirt were streaming live, one reading per second at normal speed.

| Vital | Demo source |
|---|---|
| Heart rate, HRV, activity | MMASH subject 22, a 30-minute stretch of day 1 (looped) |
| Blood oxygen | BIDMC records 01 and 03 (normal) and 04 (low) |
| Breathing rate | BIDMC records 02 and 03 (normal) and 04 (scenario) |
| Skin temperature, stress | Generated, labeled simulated |
| Blood pressure | Preset cuff reading |
| Blood glucose | Spoken by the astronaut after a finger-stick check |

A scenario fades in over about 90 seconds and out over about 60. Any vital that gets a simulated shift on top of a recording is marked so the screen can label it.

### 2. Learning

[`src/lib/baseline.ts`](../src/lib/baseline.ts) keeps a running mean and spread for each vital (Welford's method, with slow forgetting so the baseline follows the person over weeks rather than minutes).

- Seeded from MMASH subject 22's awake day and the normal BIDMC records.
- Scores a 15-second average, so one noisy sample never raises a flag.
- Stops learning a vital once it drifts toward concern (1.5 spreads), so a slow problem can't teach Cosmo that it is normal.
- Outputs a deviation score only. It never decides severity.

[`src/lib/watch.ts`](../src/lib/watch.ts) turns deviations and the last minute's trend into proactive check-ins. Forecasts are straight-line extrapolations and are spoken as "if it keeps going like this".

[`src/lib/memory.ts`](../src/lib/memory.ts) remembers the person: names, family, likes, which suggestions helped, and how long to wait before replying. It is stored in the browser and never affects a protocol. Only the fact that a check-in happened goes to the mission log, never what was said.

### 3. Rules

[`src/lib/conditions.ts`](../src/lib/conditions.ts) reads the deviations, reported symptoms and last night's sleep, and returns the active conditions with a severity and the next approved steps.

| Rule | Condition | Region |
|---|---|---|
| R-O2-01 / R-O2-02 | Blood oxygen below the personal normal / below 90% or far below normal | Lungs |
| R-HR-01 / R-HR-02 | Heart rate high at rest | Heart |
| R-SLEEP-01 | Short sleep last night | Brain |
| R-STRESS-01 | Stress index high | Mind |
| R-MIND-01 | Low mood | Mind |
| R-MIND-02 | Crisis support | Mind |
| R-CHEST-01 | Chest pain | Heart |
| R-FLANK-01 | Flank pain, leading to a guided kidney ultrasound | Kidneys |
| R-GLU-01 | Finger-stick blood glucose out of range | — |

All rules are marked **example protocol, needs medical review**. Thresholds use widely published adult reference ranges (SpO2 95–100%, resting heart rate 60–100 bpm, breathing 12–20 per minute). No drug or dose is ever named.

When the astronaut is alone during a major alert, Cosmo only asks yes-or-no questions, so they never need to say more than one word.

### 4. Voice

| File | Job |
|---|---|
| [`voice.ts`](../src/lib/voice.ts) | Chrome speech recognition and speech output. Runs continuously while "Hey Cosmo" is on, filters out Cosmo's own voice, and lets the astronaut talk over Cosmo. |
| [`wake.ts`](../src/lib/wake.ts) | Loose "Hey Cosmo" matching, since the recognizer often hears "cosmos", "kosmo" or "cozmo". |
| [`brain.ts`](../src/lib/brain.ts) | The on-board dialogue manager: about 60 intents, pending questions, the try → observe → reassess loop, emergency and crisis flows. Works with no network. |
| [`agent.ts`](../src/lib/agent.ts) | Decides who answers each turn (below). |
| [`app/api/cosmo/route.ts`](../src/app/api/cosmo/route.ts) | The server route that calls the language model. |

#### Who answers each turn

The on-board brain always runs first, then `agent.ts` picks one of three modes:

| Mode | Used for | What the model may do |
|---|---|---|
| **exact** | Emergencies, crisis support, yes/no flows, guided procedures, anything that changes the scenario | Nothing. These never reach the model. |
| **reword** | Readings and health advice | Rephrase only. Every number must survive, checked on the server. |
| **agent** | Everything else | Lead the conversation, with the readings, active conditions, memory and history in front of it. Only whitelisted non-medical actions (open a tab, start a Mind activity, remember a fact) are accepted. |

Any model reply that names a drug or dose is discarded. On any error the on-board reply is used, so Cosmo always answers.

#### Model providers

The route speaks the OpenAI-compatible chat format and reads its settings from environment variables, never from the repo:

| Variable | Provider |
|---|---|
| `OPENROUTER_API_KEY` | OpenRouter (tried first) |
| `GEMINI_API_KEY` | Google Gemini, through its OpenAI-compatible endpoint |
| `GROQ_API_KEY` | Groq |
| `COSMO_MODEL_BASE_URL` + `COSMO_MODEL_API_KEY` | Any other endpoint, such as `http://localhost:11434/v1` for Qwen in Ollama |
| `COSMO_MODEL_NAME` | Optional model ID. Without it, a fast model is picked from the provider's list. |

Visiting `/api/cosmo?models=1` lists the models the configured keys can use.

## Screens

| Path | What it shows |
|---|---|
| `/` | Space scene with a procedural Earth. Tapping the wrist hologram zooms into the device. |
| `/cosmo` | The device screen: holographic body map, vitals, Mind deck, radiation, labs (OSD-575) and Earth link. |

The holographic body is the MakeHuman base mesh, baked by [`scripts/bake-body.mjs`](../scripts/bake-body.mjs) into a 314 KB binary. Three layers share it (skin, wireframe, point cloud), and body zones tint orange or red when a region inside has an alert.
