# Market Forge Roadmap

## Purpose of This Document

This roadmap defines the recommended order for building Market Forge.

The roadmap is intentionally incremental.

The goal is to avoid building a massive amount of content before the core simulation and gameplay loop are proven.

---

# Phase 0: Project Foundation

Goals:

- Establish repository structure
- Add documentation
- Configure development tooling
- Define core types
- Create test setup

Deliverables:

- React + TypeScript + Vite project
- Linting
- Formatting
- Vitest
- Initial project folders
- Documentation loaded into repo

Exit criteria:

- Project runs locally
- Tests run
- Core docs are accessible
- No gameplay yet required

---

# Phase 1: Simulation Core

Goals:

- Build the simulation engine independently from the UI
- Support deterministic seeded outcomes

Deliverables:

- Customer segment model
- Channel model
- Campaign input
- Funnel simulation
- Budget logic
- Basic metrics
- Randomness
- Explanation metadata
- Unit tests

Initial channels:

- Social ads
- Search ads
- Local/direct outreach

Exit criteria:

- Simulation can run from tests without React
- Different strategies create different result distributions
- Same seed reproduces same output
- Results can explain primary success/failure factors

---

# Phase 2: Scenario Data System

Goals:

- Make scenarios data-driven
- Implement validation

Deliverables:

- Scenario schema
- Business schema
- Customer segment schema
- Objectives
- Constraints
- Events
- Scenario loader
- Validation

Exit criteria:

- Coffee-shop scenario can be defined without hardcoding business rules in UI

---

# Phase 3: Basic Game Shell

Goals:

- Create the playable desktop interface

Deliverables:

- Main navigation
- Business screen
- Scenario brief
- Campaign builder
- Basic analytics
- Time controls

Exit criteria:

- Player can configure and launch a campaign through UI

---

# Phase 4: Coffee Shop Scenario 1

Goals:

- Produce first complete playable scenario

Scenario:

**First Customers**

Teach:

- Audience fit
- Budget
- Offer

Deliverables:

- Client
- Mentor
- Customer segments
- Campaign choices
- Results
- Success/failure

Exit criteria:

- New player can complete scenario without developer assistance

---

# Phase 5: Mentor and Hint System

Goals:

- Turn feedback into teaching

Deliverables:

- Mentor character
- Mentor dialogue
- Free first hint
- Escalating hints
- Post-campaign debrief
- Basic mentor relationship

Exit criteria:

- Player understands why campaign succeeded or failed

---

# Phase 6: Career Progression Foundation

Goals:

- Add persistence and progression

Deliverables:

- Career profile
- XP
- Mastery
- Reputation
- Skills
- Career title
- Basic achievement system

Exit criteria:

- Scenario outcome changes persistent career state

---

# Phase 7: Save and Resume

Goals:

- Make progression persistent

Deliverables:

- Local save
- Autosave
- Load career
- Save versioning

Exit criteria:

- Player can close game and resume safely

---

# Phase 8: Coffee Shop Scenario 2

Scenario:

**Morning Rush**

Teach:

- Channel fit
- Basic metrics
- Audience behavior

Add:

- More campaign complexity
- Reduced hand-holding

Exit criteria:

- Scenario builds on lessons from Scenario 1

---

# Phase 9: Coffee Shop Scenario 3

Scenario:

**Growing Pains**

Teach:

- Analytics
- Campaign adjustment
- Simple random event

Add:

- Business growth visualization
- Campaign checkpoint
- More independent decision-making

Exit criteria:

- Three-scenario arc feels connected

---

# Phase 10: Vertical Slice Polish

Goals:

- Make first arc feel like a game

Deliverables:

- Improved art
- Animation
- Sound where useful
- Better transitions
- Achievement feedback
- Business growth states
- UX refinement

Exit criteria:

- Coffee-shop vertical slice is fun, understandable, and presentable

---

# Phase 11: Balance Testing

Goals:

- Validate simulation fairness

Deliverables:

- Automated simulation runs
- Strategy comparisons
- Win-rate analysis
- Randomness analysis
- Difficulty tuning

Exit criteria:

- Good strategy generally beats bad strategy
- Luck matters but does not dominate

---

# Phase 12: Add Email Marketing

Goals:

- Expand channel variety

Deliverables:

- List model
- Segmentation
- Open/click behavior
- Retention concepts

---

# Phase 13: Add SEO and Content

Goals:

- Introduce slow, compounding channels

Deliverables:

- Organic growth
- Search competition
- Delayed results
- Content relevance

---

# Phase 14: Complete Coffee Shop Arc

Goals:

- Expand from small business to major competitor

Possible stages:

- Second location
- Regional expansion
- Large competitive brand

Add:

- Stronger competition
- Larger budgets
- More channels
- More independence

---

# Phase 15: Job Choice System

Goals:

- Introduce career branching

Deliverables:

- Multiple offers
- Salary
- Stress
- Growth potential
- Risk
- Choice persistence

---

# Phase 16: Personal Finance System

Goals:

- Add RPG-style life progression

Deliverables:

- Paycheck
- Estimated expenses
- Discretionary income
- Upgrades
- Hint coins
- Financial pressure

---

# Phase 17: Additional Mentors

Goals:

- Add specialist viewpoints

Possible mentors:

- Analytics
- Brand
- Paid media
- SEO
- Turnaround

Add:

- Mentor collaboration
- Disagreement
- Referrals

---

# Phase 18: SaaS Business Arc

Goals:

- Prove industry-specific simulation

Teach:

- Trials
- CAC
- LTV
- Churn
- Longer funnels
- Recurring revenue

Exit criteria:

- SaaS feels meaningfully different from coffee shop

---

# Phase 19: Ecommerce Arc

Teach:

- Product margins
- Seasonal demand
- Retargeting
- Cart conversion
- Shipping effects where marketing-relevant

---

# Phase 20: Local Services Arc

Teach:

- Geography
- Lead quality
- Search intent
- Direct outreach
- Appointment conversion

---

# Phase 21: Turnaround System

Goals:

- Add diagnostic gameplay

Deliverables:

- Historical campaign data
- Existing marketing damage
- Budget triage
- Stabilization
- Recovery

Mentor support should decrease with player experience.

---

# Phase 22: Advanced Random Events

Add:

- Competitor responses
- Economic changes
- Platform changes
- Reputation crises
- Seasonal disruption

---

# Phase 23: Advanced Mentor Behavior

Add:

- Conflicting advice
- Imperfect advice
- Outdated assumptions
- Player disagreement
- Respect gains for correct independence

---

# Phase 24: Deeper Career Branches

Add:

- Specialist reputation
- Industry reputation
- High-risk job offers
- Recovery careers
- Prestigious referrals

---

# Phase 25: Late-Game Marketing

Goals:

- Remove most hand-holding

Add:

- Noisy data
- Ambiguous diagnoses
- Multiple valid strategies
- Major budgets
- Serious consequences

---

# Phase 26: Retirement

Deliverables:

- Retirement eligibility
- Career retrospective
- Final title
- Career statistics
- Ending variants

---

# Phase 27: Post-Retirement Consulting

Optional end-game extension:

- Elite consulting
- Minimal mentor access
- Difficult special scenarios
- High stakes

---

# Phase 28: Full Version 1 Content Pass

Goals:

- Ensure career has enough strong content

Target:

- Approximately 30-50 hours where justified

Do not pad playtime.

---

# Phase 29: Accessibility and Quality Pass

Deliverables:

- Keyboard support
- Contrast review
- Text scaling
- Error handling
- Save migration testing
- Performance review

---

# Phase 30: Release Preparation

Deliverables:

- Production build
- Installer or deployment path
- Documentation
- Crash/error handling
- Final balance pass

---

# Deferred Post-V1 Features

Possible later features:

- Sandbox mode
- Mobile/tablet
- Custom real-world scenarios
- AI-evaluated free-form creative
- Scenario editor
- Cloud saves
- Additional industries
- Advanced professional mode
- More retirement content

---

# Roadmap Rules

1. Do not skip vertical-slice validation.
2. Do not build large content sets before simulation quality is proven.
3. Keep systems modular.
4. Test simulation rules before adding more industries.
5. Every phase should leave the game runnable.
6. Prefer finished thin slices over half-built broad systems.
7. Do not treat this roadmap as a requirement to build everything at once.

The ultimate roadmap principle is:

**Build one fun marketing game loop, prove it, then grow the world around it.**
