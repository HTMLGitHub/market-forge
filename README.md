# Market Forge

Market Forge is a desktop-first marketing simulation game designed to teach complete beginners how marketing works through realistic, game-driven practice.

The project blends:

- Marketing education
- Marketing simulation
- Tycoon-style progression
- RPG-like career development
- Story and mentor relationships

The core goal is simple:

**Make learning marketing fun enough that players want to keep playing.**

---

## Current Status

Market Forge is currently in the planning and architecture stage.

The immediate development target is a small but polished vertical slice centered on a fictional neighborhood coffee shop.

That vertical slice will prove:

- The marketing simulation is understandable
- Player decisions meaningfully affect outcomes
- The game is fun
- Failure teaches useful lessons
- Career progression feels rewarding

Do not attempt to build the entire long-term game before the vertical slice is proven.

---

## Version 1 Audience

Version 1 is designed primarily for:

- Complete marketing beginners
- Aspiring entrepreneurs
- Startup founders
- Freelancers
- Small business owners
- People who prefer learning through games and simulation

The game should assume the player may initially know almost nothing about marketing terminology or campaign strategy.

---

## Core Gameplay Loop

The primary loop is:

1. Receive a business problem
2. Review the business and market
3. Study customer segments
4. Plan a marketing campaign
5. Launch it
6. Advance simulated time
7. Observe results
8. Adjust where appropriate
9. Succeed or fail
10. Review the outcome with a mentor
11. Earn progression and consequences
12. Move into the next challenge

In short:

**Understand -> Decide -> Launch -> Observe -> Adapt -> Learn -> Progress**

---

## First Vertical Slice

The first playable arc should use one fictional neighborhood coffee shop.

Recommended stages:

1. First Customers
2. Morning Rush
3. Growing Pains

The same business should persist and visibly grow.

Initial marketing channels:

- Social media advertising
- Search advertising
- Local/direct outreach

---

## Architecture Principles

Market Forge should be built around several important rules.

### Simulation is independent from UI

The marketing engine must not live inside React components.

### Scenarios are data-driven

Businesses, customer segments, objectives, constraints, mentors, events, and campaigns should be defined through structured content data.

### Randomness is seeded

Simulation outcomes should be reproducible for testing and debugging.

### Results are explainable

The game should know why a campaign succeeded or failed.

### AI is optional

Core gameplay must not require live AI or an internet connection.

### Desktop first

Version 1 prioritizes a strong desktop experience.

---

## Recommended Stack

Current recommended stack:

- React
- TypeScript
- Vite
- Zustand
- Tailwind CSS or CSS Modules
- Recharts
- Zod
- Vitest
- Playwright
- IndexedDB for early local saves

Possible later additions:

- Supabase
- Tauri
- Phaser
- AI integrations

---

## Project Documentation

Read these files before making major gameplay or architectural changes:

- `docs/PRODUCT_VISION.md`
- `docs/GAMEPLAY.md`
- `docs/CAREER_PROGRESSION.md`
- `docs/MENTOR_SYSTEM.md`
- `docs/SIMULATION_ENGINE.md`
- `docs/SCENARIO_SYSTEM.md`
- `docs/UI_UX.md`
- `docs/DATA_MODEL.md`
- `docs/TECH_STACK.md`
- `docs/MVP_SCOPE.md`
- `docs/ROADMAP.md`
- `CODEX_INSTRUCTIONS.md`

These documents define the current design intent.

---

## Suggested Repository Structure

```text
market-forge/
├── README.md
├── CODEX_INSTRUCTIONS.md
├── docs/
│   ├── PRODUCT_VISION.md
│   ├── GAMEPLAY.md
│   ├── CAREER_PROGRESSION.md
│   ├── MENTOR_SYSTEM.md
│   ├── SIMULATION_ENGINE.md
│   ├── SCENARIO_SYSTEM.md
│   ├── UI_UX.md
│   ├── DATA_MODEL.md
│   ├── TECH_STACK.md
│   ├── MVP_SCOPE.md
│   └── ROADMAP.md
└── src/
```

The `src/` structure should be finalized after Codex reviews the specs and proposes the initial architecture.

---

## Development Approach

Recommended development sequence:

1. Read all specs
2. Review the repository
3. Propose architecture
4. Build simulation core
5. Test simulation
6. Create data-driven scenario layer
7. Create game shell
8. Build first coffee-shop scenario
9. Add mentor and hint systems
10. Add career progression
11. Add persistence
12. Complete the vertical slice
13. Balance and polish
14. Expand content only after the core is proven

---

## First Codex Prompt

A recommended first request to Codex is:

```text
Read README.md, CODEX_INSTRUCTIONS.md, and every Markdown file in docs/.

Do not modify the repository yet.

Analyze the Market Forge requirements and inspect the current repository.

Then propose a technical architecture and phased implementation plan for the Version 1 coffee-shop vertical slice.

Your response should identify:

1. Recommended project structure
2. Core domain modules
3. Simulation-engine architecture
4. Scenario data format
5. Persistence approach
6. UI architecture
7. Testing strategy
8. Major implementation risks
9. Any contradictions or unclear requirements in the specs
10. Recommended order of implementation

Keep the solution as simple and modular as possible.

Do not begin broad implementation until the architecture has been reviewed and approved.
```

---

## Long-Term Direction

The full game may eventually include:

- Multiple industries
- Branching careers
- Specialist mentors
- Turnaround marketing
- Persistent relationships
- Personal finances
- Stress and career tradeoffs
- Advanced marketing metrics
- Difficult late-game scenarios
- Retirement
- Post-retirement consulting
- Approximately 30-50 hours of meaningful career gameplay where strong content justifies it

Future expansions may include:

- Sandbox mode
- Mobile/tablet support
- Custom real-world scenarios
- AI-assisted creative evaluation
- Cloud saves
- Additional industries

---

## Guiding Principle

Market Forge should never become a textbook disguised as a game.

It should be a real game whose core mechanics happen to teach real marketing.
