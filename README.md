# WAVELOCK

> **"One Tap. Four Waves. Three Cores Locked in Harmony."**  
> A tactile daily sonar resonance brainteaser built natively on **Devvit Web (`@devvit/web@0.15.6`)** for **Reddit's Game of the Day Hackathon 2026**.

[![License: MIT](https://img.shields.io/badge/License-MIT-d4af37.svg)](./LICENSE)
[![Platform: Devvit Web](https://img.shields.io/badge/Devvit_Web-0.15.6-FF4500.svg)](https://developers.reddit.com/)
[![Solvability: 365 Days Verified](https://img.shields.io/badge/Exact_BFS_Proof-365%2F365_Verified-0284c7.svg)](#deterministic-daily-seed--exact-bfs-solvability-proof)

---

## Overview

**WAVELOCK** unites an entire Reddit community every day at `00:00 UTC` around a single, deterministic $6 \times 6$ oceanographic acoustic puzzle. Inspired by Dieter Rams' precision instruments and classic editorial puzzle columns, WAVELOCK requires **zero swipe gestures** (eliminating mobile Reddit feed scroll/back-swipe conflicts) and **zero text tutorials**.

### The 3-Second Rule

1. **Tap any open grid cell** to fire four orthogonal sonar shockwaves (`North`, `East`, `South`, `West`).
2. The **first signal core** hit along each wave ray glides smoothly until stopped by the board rim, a riveted **Reef Anchor (`■`)**, or another **Signal Core**.
3. **Lock all three Okabe-Ito colorblind-safe geometric cores** (`▲ Solar`, `◆ Cobalt`, `● Rose`) onto their matching phase rings simultaneously within **Par (`4–6` pulses)**!

### Four Emergent "Aha!" Tactics

- **Multi-Surge Alignment (`⚡x2 / ⚡x3`)**: Strike the orthogonal intersection of 2 or 3 cores to propel multiple pieces into position with a single pulse.
- **Wave Shadowing**: A closer core shields any core behind it along the same row or column.
- **Mutual Core Stoppers (`⚓`)**: Slide one core ahead of time to act as a temporary bumper so a second core stops cleanly on an open-water phase ring.
- **Recessed Brass Grooves (`/ \`) & Weekend Phase Portals (`◎`)**: Ground-level brass tracks let overhead waves pass straight through while deflecting sliding cores by $90^\circ$; Saturday/Sunday Master boards unlock linked inner-grid phase tunnels.

---

## Sample Daily Walkthrough — `#Day 27` (`2026-11-27` · Refraction Protocol · Par 5)

Every daily board is 100% deterministic. Below is the exact starting matrix and 5-step optimal solution for **`#Day 27` (`2026-11-27`)**:

```text
      A     B     C     D     E     F
  1 [ · ] [ · ] [ · ] [ · ] [ ◯ ] [ ■ ]    Cores:   ▲ Solar @ B2  | ◆ Cobalt @ F3 | ● Rose @ B3
  2 [ · ] [ ▲ ] [ · ] [ · ] [ · ] [ · ]    Targets: △ Solar @ C6  | ◇ Cobalt @ F6 | ◯ Rose @ E1
  3 [ · ] [ ● ] [ · ] [ ■ ] [ · ] [ ◆ ]    Grooves: / @ C4        | \ @ D4, C5
  4 [ · ] [ · ] [ / ] [ \ ] [ · ] [ · ]    Anchors: ■ @ F1, D3, E5, A6, B6, E6
  5 [ · ] [ · ] [ \ ] [ · ] [ ■ ] [ · ]
  6 [ ■ ] [ ■ ] [ △ ] [ · ] [ ■ ] [ ◇ ]
```

| Step | Pulse Drop | Acoustic Causal Chain | Board State `[▲, ◆, ●]` |
| :---: | :---: | :--- | :---: |
| **`01`** | **`A3`** | East wave propels `● Rose (B3)` until cushioned by `■ Anchor (D3)`. | `[B2, F3, C3]` |
| **`02`** | **`C6`** | North wave passes straight over floor grooves `C5(\)` & `C4(/)` to slide `● Rose (C3)` to the top rim `C1`. | `[B2, F3, C1]` |
| **`03`** | **`B1`** (`⚡x2`) | **Dual-Core Surge**: East wave locks `● Rose` against `■ F1` onto **`E1` (`◯` LOCKED)** while South wave slides `▲ Solar (B2)` against `■ B6` to `B5`. | `[B5, F3, E1]` |
| **`04`** | **`F2`** | South wave glides `◆ Cobalt (F3)` straight onto **`F6` (`◇` LOCKED)**. | `[B5, F6, E1]` |
| **`05`** | **`A5`** (`🔀`) | **Brass Bank-Shot Finish**: East wave drives `▲ Solar (B5)` into `C5 (\)`, turning $90^\circ$ South onto **`C6` (`△` WAVELOCK!)**. | **`[C6, F6, E1]`** |

---

## Architecture & Native Reddit Integration

```mermaid
flowchart LR
    subgraph Client ["Devvit WebView Client (React 18 + SVG + WebAudio)"]
        P["preview.html<br/>Zero-Scroll Inline Feed Card"] -- "requestExpandedMode(event, 'game')" --> G["game.html<br/>Responsive 6x6 Sonar Workbench"]
        G --> A["9-Channel Procedural<br/>WebAudio Synthesizer"]
    end

    subgraph Shared ["Isomorphic Core (src/shared)"]
        E["FNV-1a + Mulberry32<br/>46,656-State Exact BFS"]
        S["Two-Phase Snapshot<br/>Fixed-Point Physics"]
    end

    subgraph Server ["Devvit Express Server + Redis + Scheduler"]
        API["Authoritative Anti-Cheat<br/>Event & Timing Verifier"]
        R[("Devvit Redis<br/>Histogram · Top 10 · Streaks")]
        C["reddit.submitComment<br/>Spoiler-Free Emoji Log"]
        CRON["Cron (0 0 * * *) + Mod Menu<br/>Idempotent Daily Post"]
    end

    G <-->|"REST JSON (/api/*)"| API
    Client -.-> Shared
    Server -.-> Shared
    API --> R
    API --> C
    CRON --> R
```

### Key Reddit-Native Capabilities

| Feature | Implementation Highlights |
| :--- | :--- |
| **Zero-Scroll Inline Feed Card** | Dedicated `preview.html` entrypoint renders a live miniature SVG matrix, solver count, average pulses, and active streak with `<440px` mobile compact adaptation and synchronous `requestExpandedMode`. |
| **1-Click Spoiler-Free Comment Share** | Calls server-side `reddit.submitComment` with Redis idempotency anti-spam locks, optional `>!spoiler!<` strategy tags, automatic `USER -> APP` fallback for unreviewed hackathon builds, plus clipboard copy backup. |
| **Live Redis Curve & Top 10 Leaderboard** | Real-time 6-bucket pulse distribution histogram (with `Pioneer #1 Solver` zero-division protection), cross-day UTC streaks, composite ranking (`netMoves` → `FLAWLESS` zero-undo → `solveMs`), and pinned `#myRank` personal comparison row. |
| **Dual-Track Isolation (Daily + Vault)** | **Daily Challenge** enforces single-session integrity anchored to `postData.puzzleDate`; **Archive & Procedural Vault** lets judges play past dailies (with historical curves) or infinite `LAB-PAR4/5/6` seeds without polluting daily rankings. |
| **Anonymous Judge Compatibility** | Logged-out visitors can launch, undo/reset with persistent local drafts, solve, view hypothetical percentile curves, watch isolated optimal replays, and copy share logs (`200 OK` end-to-end, zero `401` walls). |
| **Automated Daily Cron & Mod Menu** | `0 0 * * *` UTC scheduler, `onAppInstall` auto-seeding, and a 1-click Moderator Menu action protected by atomic `hSetNX` daily locks. |

---

## Deterministic Daily Seed & Exact BFS Solvability Proof

Every daily puzzle is derived from `WAVELOCK-2026-FINAL-YYYY-MM-DD` via 32-bit `FNV-1a` hashing and `Mulberry32` PRNG:

1. **Complete State-Graph Search**: Because terrain is static, board states map bijectively onto $36^3 = 46,656$ core triplets. Level-order BFS from `startCores` guarantees that any target triplet first reached at depth $d = \text{Par}$ has an **exact mathematical shortest solution of $\text{Par}$ pulses**.
2. **Six-Stage Aesthetic Sieve**: Every accepted puzzle is proven to have `0` infinite loops, at least one multi-core surge (`displaced >= 2`), at least one bank-shot or core-stopper interaction, no consecutive same-cell spam, and tight solution convergence (`1 <= optimalWays <= 3`).
3. **Permutation-Symmetric Physics**: Multi-core collisions (including 3-way same-cell contention and portal-mouth edge swaps) resolve via a **Two-Phase Snapshot Fixed-Point Solver**, verified across `31,500+` 6-permutation fuzz runs and **365 consecutive days (`100.0%` pass rate, `~6 ms/day`)**.
4. **Zero-Leak Server Anti-Cheat**: `GET /api/init` records authoritative `startedAt` and strips `solutionDrops` until solved; `POST /api/submit-run` replays every move server-side while rejecting forged trajectories, `dt < 180 ms` burst bots, or spoofed elapsed clocks.

---

## Repository Structure

```text
app/
├── devvit.json                  # Devvit Web v1 manifest (inline preview, game, cron, mod menu, permissions)
├── package.json                 # Locked @devvit/web@0.15.6, React 18, Express 4, Vite 6, Vitest
├── src/
│   ├── shared/
│   │   ├── types.ts             # Isomorphic DTOs & trajectory contracts
│   │   └── engine.ts            # Two-phase snapshot physics, BFS generator, & replay verifier
│   ├── client/
│   │   ├── preview.html/.tsx    # Zero-scroll inline feed card
│   │   ├── game.html/.tsx       # Responsive workbench (hover ghost + touch 2-tap confirm + replay)
│   │   ├── guestStorage.ts      # Unified anonymous session persistence
│   │   ├── audio.ts             # 9-channel procedural WebAudio ADSR synthesizer (0 external MP3s)
│   │   ├── styles.css           # Editorial print & deep-sea instrument design tokens (>=44px targets)
│   │   └── components/          # AcousticBoard (piecewise rAF animation), ResultDrawer, VaultModal
│   └── server/
│       ├── index.ts             # Devvit Serverless entrypoint
│       ├── app.ts               # Express API routes, anti-cheat, Redis persistence, & cron handlers
│       ├── storage.ts           # Runtime storage interface
│       └── memoryBackend.ts     # In-memory Redis/Reddit adapter for local sandbox & tests
├── scripts/
│   └── local-sandbox.ts         # Standalone local full-stack simulator with Reddit feed wrapper
└── tests/
    └── wavelock.test.ts         # 365-day BFS benchmark, 6-permutation fuzz, & R1-01 anti-cheat regressions
```

---

## Local Verification & Devvit Deployment

```bash
# 1. Install dependencies
npm install

# 2. Run strict dual-target TypeScript check & full Vitest suite (incl. 365-day solvability proof)
npm run check
npm test

# 3. Build production client & CommonJS server bundles
npm run build

# 4. Launch standalone local full-stack sandbox (no external credentials required)
npm run dev:local
# -> Open http://127.0.0.1:4173/reddit-post

# 5. Deploy to a public test subreddit (<200 members) WITHOUT submitting for public review
npx devvit login
npx devvit upload
npx devvit install r/<YourPublicTestSubreddit>
```

> **Hackathon Compliance Note**: Per official rules, deploy strictly via `devvit upload` + `devvit install` on a self-moderated public test subreddit (`<200` subscribers). **NEVER run `devvit publish` or submit for Public Review** prior to judging completion. Verified Devvit app slug: `wavelock-daily` (UI brand title: `WAVELOCK`).

---

## License

Released under the [MIT License](./LICENSE). 100% original TypeScript source code, vector SVG artwork, and procedural WebAudio synthesis.
