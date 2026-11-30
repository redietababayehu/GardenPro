# 🌱 GardenPro

**An audio-first smart-glasses app that helps blind and low-vision children identify plants and care for them independently.**

> 📄 *GardenPro: Confidence-Aware Plant Identification and Longitudinal Tracking Using Audio-First Smart Glasses for Accessible Gardening* (IEEE UEMCON 2026, accepted)
>
> ℹ️ This is a showcase repository. The source code is part of ongoing research at Trinity Western University and isn't public yet. This page covers what the project does, how it works, and what I learned building it.

---

## The problem

Gardening is a hands-on, sensory activity that blind and low-vision children can enjoy, but most of its information is visual: *What plant is this? Is it healthy? Is it growing?* Existing assistive smart glasses mostly target adults and general object recognition, not a child tending a garden over weeks.

GardenPro lets a child point their glasses at a plant, hear what it is, and track how it changes over time, all through voice and audio.

## What it does

- **Identifies plants out loud.** The glasses take a photo and GardenPro says what the plant is.
- **Is honest about uncertainty.** If the app isn't sure, it says so and responds differently, instead of stating a wrong answer confidently.
- **Recognizes seeds.** It detects when the child is holding a seed rather than a grown plant, before trying to identify a species.
- **Tracks growth over time.** Children can name their plants and check back later to hear how each one is growing.
- **Gives spoken care guidance.** It explains what the plant needs at its current growth stage.
- **Runs on voice commands.** No screen required.

## How it works

```mermaid
flowchart TD
    A[👓 Glasses camera captures photo] --> B{Seed or plant?<br/>Claude Vision}
    B -- Seed --> S[Seed response]
    B -- Plant --> C[Species identification<br/>PlantNet API]
    C --> D[CARA:<br/>confidence tier]
    D --> E[Growth stage analysis<br/>Claude]
    E --> F[Plant history<br/>MentraOS storage]
    F --> G[Spoken response<br/>ElevenLabs TTS]
    S --> G
    V[🎙️ Voice command] --> N[Nickname matching<br/>Soundex]
    N --> F
```

### CARA: Confidence-Aware Adaptive Response Architecture

Plant identification models return a confidence score, but a sighted user can glance at the result and judge it. A blind child can't, so a confidently wrong answer is worse than no answer. GardenPro uses **CARA** to map PlantNet's confidence scores to *qualitatively different* spoken responses. A high-confidence match is stated plainly, a medium one is hedged, and a low one prompts the child to try again or describe what they're feeling, rather than guessing.

### Keeping the same plant the same plant

A plant looks very different as a seedling and when fully grown, so it can come back as a different species from one week to the next. GardenPro uses a cross-modal consistency mechanism so a child's tracked plant stays the same plant across growth stages.

## Tech stack

| Layer | Tools |
|---|---|
| Platform | MentraOS, Mentra Live smart glasses |
| Language | TypeScript (Bun runtime) |
| Species ID | PlantNet API |
| Vision & growth analysis | Claude (Anthropic) |
| Speech output | ElevenLabs TTS |
| Storage | MentraOS simpleStorage |
| Voice matching | Soundex phonetic matching |

## Engineering challenges I solved

- **Audio timing over Bluetooth.** Speech output was cut off or delayed over the glasses' Bluetooth SCO audio channel. I reworked the TTS timing so responses play reliably.
- **The app listening to itself.** The glasses' microphone picked up GardenPro's own speech and treated it as a new command, creating a feedback loop. I fixed this by filtering self-generated audio.
- **Speech-to-text vs. plant nicknames.** Kids give plants names like "Sunny," which speech recognition often mishears. Soundex phonetic matching finds the right plant even when the transcription is off.
- **Data persistence.** I fixed failures where plant histories didn't save or load correctly between sessions.

## User evaluation

I ran a **5-task usability study with 13 participants** (mostly sighted adults wearing blindfolds, plus one blind adult). I also created the full set of study materials: facilitator scripts, and questionnaires.

**Next steps:**  testing with blind and low-vision children, and improving command recognition

## Community input

GardenPro was shaped by early outreach to **Blind Beginnings**, a BC organization supporting blind and partially sighted children and their families, to make sure the project addressed real needs.

## My role

Research Assistant: built the MentraOS app end-to-end, designed the audio interaction, implemented CARA in the system, ran the usability study, and co-authored the paper.

---

📫 Questions about this project? Reach me through my [GitHub profile](https://github.com/redietababayehu) or [portfolio](https://redietababayehu.github.io).
