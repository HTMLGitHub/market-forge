# Market Forge Tech Stack

## Purpose of This Document

This document defines the recommended Version 1 technical architecture for Market Forge.

The stack should support:

- Desktop-first gameplay
- Rich 2D UI
- Data-driven scenarios
- Deterministic simulation
- Save/load
- Automated testing
- Future backend integration
- Optional AI-assisted features later

The technical architecture should serve the game design, not dictate it.

---

# 1. Core Recommendation

Recommended Version 1 stack:

- React
- TypeScript
- Vite
- Zustand
- Tailwind CSS or modular CSS
- Recharts
- Zod
- Vitest
- Playwright

Optional later additions:

- Supabase
- Tauri
- Phaser
- AI provider integration

---

# 2. Application Framework

Use:

**React + TypeScript + Vite**

Reasons:

- Fast development
- Strong ecosystem
- Good desktop browser support
- Easy component architecture
- Type safety
- Familiar tooling
- Future packaging options

---

# 3. TypeScript

TypeScript should be used throughout application logic.

Strong typing is especially important for:

- Scenario definitions
- Simulation inputs
- Simulation outputs
- Career state
- Events
- Save games

Avoid widespread `any`.

---

# 4. State Management

Recommended:

**Zustand**

Use it for client-side application state such as:

- Active career
- Current scenario
- UI state
- Campaign drafts
- Settings

Keep simulation logic outside Zustand stores.

---

# 5. Simulation Engine

The simulation engine should live in its own domain module.

Suggested path:

`src/game/simulation/`

It should:

- Accept structured inputs
- Return structured outputs
- Support seeded randomness
- Have no React dependency
- Be heavily tested

---

# 6. Domain Layer

Recommended path:

`src/game/domain/`

Contains:

- Types
- Rules
- Entities
- Progression logic
- Scenario logic
- Career logic

UI components should consume domain outputs rather than implement business rules.

---

# 7. Content Layer

Recommended path:

`src/game/content/`

Contains:

- Businesses
- Scenarios
- Mentors
- Channels
- Customer segments
- Events
- Achievements

Prefer structured JSON or TypeScript data modules validated with schemas.

---

# 8. Validation

Recommended:

**Zod**

Use Zod or equivalent runtime validation for:

- Scenario content
- Save files
- Imported data
- AI-generated future content

Validation prevents malformed content from breaking the game.

---

# 9. Styling

Use either:

- Tailwind CSS

or

- CSS Modules

Choose one primary styling system and remain consistent.

The UI should support:

- Game panels
- Cards
- Overlays
- Tooltips
- Responsive desktop layouts
- Animation

---

# 10. Charts

Recommended:

**Recharts**

Use for:

- Revenue charts
- Funnel charts
- CAC
- ROAS
- Campaign performance
- Segment comparison

Do not use charts where simple visual indicators are clearer.

---

# 11. Animation

Recommended options:

- CSS transitions
- Framer Motion if needed

Keep animation lightweight.

Avoid turning the application into an animation framework dependency maze.

---

# 12. 2D Game Rendering

Do not require Phaser for the first vertical slice unless React/CSS proves insufficient.

Start with:

- React
- CSS
- SVG
- Canvas only where needed

Consider Phaser later for more complex animated scenes.

---

# 13. Persistence

For the first vertical slice:

Prefer a local-first save system.

Possible options:

- IndexedDB
- localStorage for very small prototype saves

Recommended:

**IndexedDB**

Use a wrapper library if helpful.

---

# 14. Backend

A backend is not required for the first playable vertical slice.

Possible future backend:

**Supabase**

Possible uses:

- User accounts
- Cloud saves
- Content updates
- Telemetry
- Achievement sync

Do not block core gameplay on backend availability.

---

# 15. Desktop Packaging

The first build may run as a browser application.

If native desktop packaging becomes useful, consider:

**Tauri**

Reasons:

- Smaller footprint than Electron
- Web frontend reuse
- Cross-platform desktop packaging

Do not add Tauri until the browser-based vertical slice works.

---

# 16. AI Integration

Live AI is optional.

Use AI only where it adds meaningful value.

Possible future uses:

- Evaluate player-written creative
- Advanced mentor dialogue
- Custom business scenarios
- Developer content generation

Core simulation must not depend on AI.

---

# 17. Internet Usage

Internet may be used during content preparation for:

- Benchmark research
- Marketing trends
- Scenario updates

Normal gameplay should not require continuous internet access.

---

# 18. Testing

Use:

**Vitest**

for:

- Simulation unit tests
- Career progression tests
- Scenario validation
- Seeded random tests

Use:

**Playwright**

for:

- Campaign flow
- Save/load
- Scenario progression
- UI regression flows

---

# 19. Seeded Randomness

Use a deterministic seeded RNG library or small internal implementation.

Never rely exclusively on `Math.random()` inside simulation code.

---

# 20. Logging

Development logging should support:

- Scenario ID
- Seed
- Campaign input
- Simulation output
- Event triggers

This makes debugging balance issues possible.

---

# 21. Project Structure

Recommended starting structure:

```text
src/
  app/
  components/
  game/
    content/
    domain/
    simulation/
    progression/
    scenarios/
    mentors/
    persistence/
  screens/
  hooks/
  utils/
  assets/
  styles/
  tests/
```

Exact structure may evolve.

---

# 22. Component Boundaries

UI components should not own simulation logic.

Bad:

`CampaignCard.tsx` calculates conversion rate.

Good:

`simulationEngine.ts` calculates results.

`CampaignCard.tsx` displays them.

---

# 23. Scenario Data

Scenario content should remain separate from components.

Bad:

A React screen contains all coffee-shop scenario values.

Good:

A scenario definition contains values and the screen renders the definition.

---

# 24. Save Architecture

Save games should include:

- Schema version
- Career state
- Active scenario
- Business states
- Relationships
- Skills
- Finances
- Achievements

Migration support should be planned early.

---

# 25. Content Versioning

Content should include versions.

This enables:

- Balance updates
- Scenario revisions
- Benchmark updates

---

# 26. Performance

Avoid unnecessary optimization before measurement.

Key priorities:

- Fast screen transitions
- Small asset sizes
- Efficient chart rendering
- Simulation calculations off UI render paths

---

# 27. Accessibility

Technical implementation should support:

- Keyboard interaction
- Semantic HTML
- Tooltips
- Focus states
- Scalable text

---

# 28. Security

If a backend is introduced:

- Do not store secrets in frontend code.
- Use environment variables correctly.
- Validate all external content.
- Follow least-privilege database rules.

---

# 29. Environment Variables

Only use environment variables for true environment-specific configuration.

Do not put scenario configuration in environment variables.

---

# 30. Build Scripts

Recommended scripts:

- `dev`
- `build`
- `preview`
- `test`
- `test:watch`
- `test:e2e`
- `lint`
- `typecheck`

---

# 31. Linting and Formatting

Use:

- ESLint
- Prettier

Automate formatting where practical.

---

# 32. CI

Once the repo stabilizes, add CI for:

- Type checking
- Unit tests
- Build
- Lint

Do not overbuild CI before meaningful code exists.

---

# 33. Asset Management

Keep assets organized by:

- Characters
- Businesses
- UI
- Icons
- Environments
- Audio

Prefer reusable modular assets.

---

# 34. Content Tooling

Future versions may benefit from an internal scenario editor.

Do not build it for the first vertical slice.

Initially, scenario definitions may be authored directly in structured files.

---

# 35. Telemetry

Telemetry is optional and should not block Version 1.

If added later, useful events may include:

- Scenario start
- Scenario completion
- Failure reason
- Hint usage
- Campaign choices

Respect privacy.

---

# 36. Dependency Discipline

Do not add libraries for trivial tasks.

Before adding a dependency, ask:

- Is this genuinely useful?
- Is it maintained?
- Can the existing stack do this?

---

# 37. Vertical Slice Stack

For the first vertical slice, the expected stack should remain roughly:

- React
- TypeScript
- Vite
- Zustand
- CSS/Tailwind
- Recharts
- Zod
- Vitest
- IndexedDB

That is enough.

---

# 38. Deferred Technology

Do not add these until needed:

- Phaser
- Tauri
- Supabase
- Live AI
- Multiplayer services
- Complex event streaming
- Microservices

---

# 39. Architectural Success Criteria

The technical stack is successful when:

1. The simulation can run without React.
2. Scenario content is data-driven.
3. Saves are versioned.
4. Tests reproduce simulations with seeds.
5. New scenarios do not require rewriting the UI.
6. The app remains easy to run locally.
7. The codebase remains readable.
8. Future backend or desktop packaging can be added later.
9. AI is optional.
10. The stack does not become more complex than the game requires.

The ultimate technical goal is:

**Build the simplest architecture that can grow with Market Forge without boxing it in.**
