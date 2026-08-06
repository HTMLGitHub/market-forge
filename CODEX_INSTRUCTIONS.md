# Market Forge Codex Instructions

## Purpose

This file defines standing instructions for Codex and other coding agents working on Market Forge.

Before making architectural or gameplay changes, read:

- `README.md`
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

These documents are the current source of truth.

---

# 1. Primary Rule

Do not invent major gameplay systems that conflict with the documented Market Forge design.

If an implementation detail is unspecified:

1. Prefer the simplest solution.
2. Keep it modular.
3. Preserve future extensibility.
4. Document the assumption.

---

# 2. Build the Vertical Slice First

Do not attempt to build the entire 30-50 hour career immediately.

The first major goal is the coffee-shop vertical slice defined in:

- `docs/MVP_SCOPE.md`
- `docs/ROADMAP.md`

Prove the core loop before expanding content.

---

# 3. Separate Simulation From UI

Core marketing simulation logic must not live in React components.

Simulation code should:

- Accept structured inputs
- Return structured outputs
- Support seeded randomness
- Be independently testable

UI code should display results and collect player input.

---

# 4. Data-Driven Scenarios

Do not hardcode scenario-specific business rules into UI components.

Businesses, scenarios, mentors, segments, events, objectives, and constraints should be defined through structured content data.

Adding a new scenario should require minimal core-code changes.

---

# 5. Preserve Explainability

Every significant campaign result should be explainable.

The engine should preserve metadata identifying:

- Positive factors
- Negative factors
- Strategy quality
- Execution quality
- Luck/random effects
- Constraint violations

Do not create opaque random outcomes.

---

# 6. Randomness Must Be Seeded

Do not rely only on `Math.random()` in core simulation logic.

Use deterministic seeded randomness.

Tests must be able to reproduce outcomes.

---

# 7. Test Simulation Logic

Add automated tests for:

- Funnel calculations
- Campaign metrics
- Channel differences
- Audience differences
- Budget behavior
- Random events
- Constraint violations
- Seed reproducibility

If changing simulation formulas, update tests.

---

# 8. Keep Marketing Realistic

Use real-world marketing concepts.

Do not replace meaningful marketing behavior with arbitrary game mechanics solely for convenience.

Gameplay balancing may simplify reality, but educational integrity matters.

---

# 9. Beginner-First Design

Version 1 is for people with little or no marketing knowledge.

Do not assume players understand:

- CAC
- ROAS
- CTR
- CPC
- LTV
- Funnel terminology

Introduce terminology progressively.

---

# 10. Do Not Turn the Game Into a Course

Marketing education must be integrated into play.

Avoid:

- Long mandatory lessons
- Quiz-heavy progression
- Walls of explanatory text

Prefer:

- Decisions
- Simulation
- Feedback
- Mentor dialogue
- Post-campaign analysis

---

# 11. Preserve Player Agency

Mentors advise.

They do not make campaign decisions for the player.

Early guidance may be direct.

Late guidance should become less prescriptive.

---

# 12. Respect Scenario Fairness

Do not require knowledge the game has not introduced.

Advanced scenarios may combine previous lessons.

They must not depend on undocumented hidden mechanics.

---

# 13. Keep Marketing Central

Do not expand Version 1 into unrelated management simulation.

Avoid building unnecessary systems for:

- HR
- Employee scheduling
- Manufacturing
- Supply chains
- Detailed accounting
- Property management

Business systems may exist only where they meaningfully affect marketing.

---

# 14. Maintain Desktop-First Scope

Version 1 is desktop-first.

Do not spend early development effort optimizing every screen for mobile.

Avoid architecture that makes future responsive support impossible.

---

# 15. AI Must Remain Optional

Core gameplay must not require live AI.

AI may later enhance:

- Player-written creative evaluation
- Mentor dialogue
- Custom scenarios

The game must remain functional without AI.

---

# 16. Backend Must Remain Optional Early

Do not require Supabase or another backend for the first vertical slice.

Local save/load is sufficient initially.

---

# 17. Prefer TypeScript Strictness

Use explicit domain types.

Avoid:

- `any`
- Unvalidated external data
- Magic strings scattered across components

Use shared enums/types/schemas where appropriate.

---

# 18. Validate Content

Validate scenario and save data.

Recommended tool:

- Zod

Malformed content should fail clearly during development.

---

# 19. Comment Non-Obvious Logic

Comment:

- Simulation formulas
- Balance assumptions
- Randomness rules
- Complex progression logic

Do not clutter obvious code with redundant comments.

---

# 20. Document Major Architectural Changes

When making a major architecture decision, record:

- What changed
- Why
- Tradeoffs
- Which docs are affected

Update documentation when design and implementation diverge.

---

# 21. Do Not Silently Change Game Rules

If implementation reveals a design conflict, do not quietly invent a new rule.

Instead:

1. Identify the conflict.
2. Propose the smallest reasonable change.
3. Update the appropriate spec after approval.

---

# 22. Keep Dependencies Controlled

Before adding a dependency:

- Confirm it solves a real problem.
- Confirm existing tools cannot reasonably solve it.
- Prefer maintained libraries.

Avoid unnecessary dependency growth.

---

# 23. Keep the Project Runnable

Each implementation phase should leave the project runnable.

Avoid long-lived broken states where practical.

---

# 24. Prefer Small, Reviewable Changes

When possible:

- Build one subsystem at a time.
- Add tests.
- Verify behavior.
- Then move forward.

Avoid giant unreviewable rewrites.

---

# 25. First Codex Task

Before implementing gameplay, Codex should:

1. Read all project specification files.
2. Inspect the existing repository.
3. Do not modify files yet.
4. Propose the architecture.
5. Identify contradictions or missing implementation decisions.
6. Produce a phased implementation plan for the vertical slice.
7. Call out major risks.
8. Wait for approval before broad implementation.

---

# 26. Recommended First Implementation Sequence

After architecture approval:

1. Project scaffolding
2. Domain types
3. Seeded RNG
4. Simulation engine
5. Simulation tests
6. Scenario schemas
7. Coffee-shop content data
8. Basic UI shell
9. Campaign builder
10. First playable scenario
11. Mentor/hint system
12. Career progression
13. Save/load
14. Additional coffee-shop scenarios
15. Polish and balance

---

# 27. Definition of Done

A feature is not done merely because it renders.

A gameplay feature should have:

- Functional behavior
- Type safety
- Appropriate tests
- Clear error handling
- Integration with persistence when required
- Alignment with documentation

---

# 28. Guiding Principle

When forced to choose between:

- More features

and

- A smaller system that is fun, understandable, testable, and expandable

choose the smaller strong system.

The ultimate instruction is:

**Build Market Forge as a real marketing game, not a dashboard with points attached.**
