# Infinite Dungeon · 無限地城

### AI-Powered TRPG · Angular 21 PWA

---

## 🎮 Live Demo

**[▶ Play Now → infinite-dungeon-bb75c.web.app](https://infinite-dungeon-bb75c.web.app)**

> Fully playable in browser. Mobile-friendly, installable as a PWA.

---

## Elevator Pitch

Building an AI-driven game is easy — building one that *behaves correctly* is the hard part. Infinite Dungeon is a single-player TRPG where Google Gemini acts as the Dungeon Master, generating rich narrative and branching choices for every turn. The challenge was making an inherently non-deterministic AI coexist with deterministic game mechanics: the AI is responsible for *storytelling*, while a server-side engine owns *all numerical outcomes*. The result is a game that feels alive and unpredictable in narrative, but provably fair and cheat-proof in mechanics.

---

## Tech Stack

![Angular](https://img.shields.io/badge/Angular-21-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Cloud_Functions_v2-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Gemini](https://img.shields.io/badge/Google_Gemini-3_Flash-4285F4?style=for-the-badge&logo=google&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-Offline_Ready-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

---

## Game Features

- 🧝 **Rich Character Creation** — Choose from multiple races (Human, Elf, Dwarf, Beastkin, Void Entity, and more) and classes (Warrior, Mage, Ranger, Rogue, Cleric, and more), each with distinct stat profiles
- 🔒 **Unlock System** — Exotic races and advanced classes are locked behind an earned-points economy, rewarding progression across multiple runs
- 🏰 **Procedural Dungeon Floors** — Each floor goes through distinct phases: Explore → Encounter → Combat → Resolution → Transition, creating a satisfying narrative rhythm
- ⚔️ **Turn-Based Combat** — Four action types (Attack, Defend, Observe, Retreat) with inventory items that modify outcomes
- 🤖 **Gemini as Dungeon Master** — AI generates the narrative, flavor text, and action choices each turn — no two runs feel the same
- 🎭 **Personality System** — Character personality (brave, cautious, playful, etc.) influences the *tone* of AI narration, not game mechanics
- 🏆 **Achievements & Cross-Run Progression** — Persistent profile tracks stats and achievements across sessions
- 📱 **Full PWA** — Installable on mobile and desktop; playable offline after first load
- 🛒 **In-App Purchases** — Server-side Apple/Google receipt verification for unlock packs
- 🌐 **Bilingual UI** — Traditional Chinese interface

---

## System Architecture

```
┌─────────────────────────────────────────────────────────┐
│  Angular 21 PWA (Browser)                               │
│  Signals · Lazy Routes · Service Worker · LocalStorage  │
└────────────────────────┬────────────────────────────────┘
                         │ HTTPS / JSON
┌────────────────────────▼────────────────────────────────┐
│  Firebase Cloud Functions v2  (Node.js + TypeScript)    │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │  Turn Orchestrator                               │   │
│  │  (pre-process → AI → post-process → validate)   │   │
│  │                                                  │   │
│  │  ┌─────────────┐ ┌─────────────┐ ┌───────────┐ │   │
│  │  │  Dungeon    │ │  Combat     │ │  Effect   │ │   │
│  │  │  Engine     │ │  Engine     │ │  Engine   │ │   │
│  │  │ (Phase FSM) │ │ (Determinist│ │ (Rules    │ │   │
│  │  │             │ │  Algorithms)│ │  JSON)    │ │   │
│  │  └─────────────┘ └─────────────┘ └───────────┘ │   │
│  │            ↓                                    │   │
│  │  AI Prompt Assembler                            │   │
│  │  (context cache · tiered model selection)       │   │
│  └──────────────────────┬──────────────────────────┘   │
│                         │                               │
│  ┌──────────────────────▼──────────────────────────┐   │
│  │  AI Response Validator                           │   │
│  │  (silent correction · boundary enforcement)     │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  Firebase Auth · Firestore · Rate Limiter               │
└─────────────────────────────────────────────────────────┘
                         │
            ┌────────────▼────────────┐
            │  Google Gemini API      │
            │  Flash · Flash Lite     │
            │  (context cache)        │
            └─────────────────────────┘
```

### Subsystem Summary

| Layer | Responsibility |
|---|---|
| **Angular PWA** | UI rendering, user input, state display, local save/load |
| **Turn Orchestrator** | Coordinates the full per-turn pipeline; phase transitions, encounter scheduling, loot |
| **Dungeon Engine** | Phase state machine (FSM); floor completion conditions; encounter spawn logic |
| **Combat Engine** | Fully deterministic damage calculations, action resolution, status effects |
| **Effect Engine** | Applies modifiers and triggers from the rules data pack |
| **AI Prompt Assembler** | Builds the structured prompt for Gemini, injects game state, selects model tier |
| **AI Response Validator** | Silently corrects out-of-bounds AI outputs before they reach the client |
| **Gemini API** | Generates narrative text and player-facing choices — no mechanical authority |

---

## Engineering Highlights

### 1 · Thin Client — All Authority Lives on the Server

The frontend renders what it's told. It sends the player's chosen action and receives a fully-resolved game state in response. No combat math, no rule lookups, no win/loss checks happen in the browser. This design was a conscious choice, not an afterthought: it means the server is the single source of truth, making the game cheat-proof and ensuring consistent behavior regardless of client state.

### 2 · Separating "Storytelling" from "Simulation"

The trickiest architectural decision was defining the AI's role precisely. Gemini is an excellent writer but a terrible accountant — it hallucinates numbers, bends rules for drama, and invents outcomes. The solution: the AI receives the *results* of the combat engine and is tasked only with narrating them. HP changes, status effects, and floor transitions are calculated deterministically *before* the AI is called; the AI's JSON output for those fields is then overwritten by the engine's authoritative values. The AI shapes the *story*; the engine shapes the *state*.

### 3 · AI Cost Optimization at Three Levels

Running an AI DM for every player turn is expensive. Three layers of optimization were layered to keep costs viable:

- **Context Caching**: The ~4,000-token system prompt (game rules, world lore, JSON schema instructions) is registered as a Gemini cached context. Cached tokens cost $0.05/1M vs $0.50/1M — a **90% cost reduction** on the most frequently used tokens.
- **Tiered Model Selection**: Simple narrative phases (exploration, rest, branching) use the lighter Gemini Flash Lite model. Complex phases requiring multi-step reasoning (combat, encounters) escalate to the more capable Flash model. Right-sizing the model per task cuts both latency and cost.
- **Minimal Thinking**: For structured JSON-output tasks where the schema is well-defined, thinking tokens are disabled entirely. The model spends zero tokens "reasoning" about format when the format is already enforced by schema.

### 4 · Data-Driven Game Balance (No Code Changes for Tuning)

All gameplay parameters — damage formulas, stat modifiers, monster difficulty curves, item effects, scene affinities — are encoded in JSON data packs loaded at runtime. Changing how a Dwarf Warrior's armor interacts with fire damage is a data edit, not a code change. This separation keeps the engine generic and lets game design iterate quickly without touching production logic.

### 5 · Monte Carlo Simulation for Balance Validation

With 30+ race/class combinations, manually validating game balance is infeasible. A custom combat simulator runs 3,000+ Monte Carlo simulations across every combination, measuring win rates against each floor difficulty tier. If any combination falls outside the target range (40–77% win rate), the simulation report flags it. This acts as an automated regression test for balance: any data pack change that accidentally makes Void Entity Mages unbeatable will be caught before it ships.

### 6 · Resilient AI Response Handling

Rejecting a malformed AI response mid-session would break the player's experience with a cryptic error. Instead, the validator layer applies a tiered correction strategy: boundary violations (HP going negative, inventory overflow) are silently clamped; unknown scene types are mapped to a safe default; structurally invalid responses trigger a lightweight retry before ever surfacing an error. The goal is that players should *never* see a failure caused by AI inconsistency — only genuine network failures produce visible errors.

---

## Development Journey

This project started as a straightforward experiment: "What if I just asked Gemini to run a TRPG?" The first version was a thin wrapper — send the player's action, get back a narrative response, display it. It worked surprisingly well for story generation, but immediately revealed a fundamental problem: the AI was *too* free. It would quietly heal the player to avoid tension, invent items that didn't exist in the inventory, and decide combat outcomes based on what made a better story rather than what the rules dictated. Fun for three turns, broken on turn four.

The engineering arc of the project became the story of progressively constraining the AI to do *only* what it's good at. A deterministic combat engine was built to own all numerical outcomes. A phase state machine was introduced to give structure to floor progression. A prompt assembler was designed to inject precise game state context before each AI call so the model could narrate correctly without needing to infer state. Finally, a validator layer was added as the last line of defense — catching and correcting anything that slipped through. Each layer was motivated by an observed failure mode, which meant the architecture grew organically from real problems rather than premature over-engineering. The cost optimization and balance simulation work came later, once the game was stable enough to think about scale.

---

## What I'd Do Differently

- **Server-Side Save Storage**: Using `localStorage` for the save slot was pragmatic for a solo project, but it ties saves to a single browser and device. A proper Firestore-backed save system keyed to the user's auth UID would make saves cross-device and recoverable — something I'd prioritize from day one in a production product.

- **Rules Engine as a Standalone Package**: The game rules and effect resolution logic are tightly coupled to the Firebase Functions deployment. Extracting the rules engine into an independent, versioned library would make it independently testable, allow faster iteration cycles without a full function deployment, and open the door to running deterministic combat simulations in CI without spinning up the full backend.

- **End-to-End Testing Coverage**: The unit test coverage on the combat and dungeon engines is solid, and the Monte Carlo simulator validates balance at scale. What's missing is a suite of E2E tests that exercise the full request pipeline against the emulator — testing that a specific sequence of player actions produces the expected state transitions end-to-end. This gap means integration-level regressions are caught by manual playtesting rather than automated checks.

---

## Links

**chengshinhung** · [LinkedIn →](#) · [GitHub → github.com/chengshinhung](https://github.com/chengshinhung)

---

> 📬 *Source code is available for review upon request during the interview process.*
