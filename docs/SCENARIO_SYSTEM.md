# Market Forge Scenario System

## Purpose of This Document

This document defines how Market Forge scenarios are structured, connected, replayed, and expanded.

Scenarios are the content layer that turns the simulation engine into actual gameplay.

A scenario should define:

- The business
- The current business state
- The player's role
- The marketing objective
- The available information
- The client or founder
- The constraints
- The allowed channels
- The target audiences
- The timeline
- The mentor involvement
- Success and failure conditions
- Rewards and consequences
- The next possible career states

This document should be treated as a source of truth for scenario behavior and structure.

---

# 1. Scenario Philosophy

Scenarios should feel like real marketing problems, not quiz questions.

A scenario should not ask:

"Which of these is the correct definition of CAC?"

Instead, it should create a situation where understanding CAC helps the player make a better decision.

The scenario system should prioritize:

- Decision-making
- Application
- Consequences
- Replayability
- Story continuity
- Increasing complexity

---

# 2. Scenario Types

Market Forge should support several scenario categories.

## Training Scenario

Purpose:

- Teach a new concept
- Introduce a new channel
- Introduce a new metric
- Demonstrate cause and effect

Characteristics:

- Strong mentor support
- Limited variables
- Lower punishment

## Growth Scenario

Purpose:

- Expand an existing business
- Increase customers, revenue, or market reach

Characteristics:

- Moderate freedom
- More competition
- More complex targets

## Launch Scenario

Purpose:

- Bring a new product or service to market

Characteristics:

- Low awareness
- Uncertain demand
- Positioning decisions

## Turnaround Scenario

Purpose:

- Diagnose and recover a failing marketing operation

Characteristics:

- Existing bad data
- Existing damage
- Limited budget
- High pressure

## Competitive Scenario

Purpose:

- Defend or gain market share against strong competitors

Characteristics:

- Higher ad costs
- Stronger market pressure
- Competitor responses

## Crisis Scenario

Purpose:

- Respond to a sudden marketing-related problem

Examples:

- Negative review wave
- Campaign backlash
- Platform cost spike
- Poor launch

## Career Test Scenario

Purpose:

- Evaluate accumulated knowledge

Characteristics:

- Less mentor support
- Multiple concepts combined
- Higher consequences

---

# 3. Business Arcs

Scenarios should usually belong to a larger business arc.

A business arc is a series of connected scenarios involving the same company.

Example:

## Morning Forge Coffee Arc

### Stage 1: Opening Week

Goal:

- Attract first customers
- Learn audience targeting

### Stage 2: Morning Rush

Goal:

- Increase repeat weekday traffic
- Learn channel fit

### Stage 3: Second Location

Goal:

- Grow without confusing the market
- Learn geographic targeting

### Stage 4: Regional Expansion

Goal:

- Compete against stronger brands
- Learn budget allocation

### Stage 5: Market Leader Challenge

Goal:

- Defend growth against a fictional national coffee chain
- Combine multiple skills

This continuity helps players become emotionally invested in the businesses they help grow.

---

# 4. Same-Company Progression

When a player advances within a business arc, the business should remember prior outcomes.

Possible persistent state:

- Brand awareness
- Reputation
- Customer base
- Financial condition
- Locations
- Client trust
- Historical campaign success
- Previous failures

The next stage should begin from the actual prior state when practical.

---

# 5. Scenario Replay Identity

Replayable scenarios must preserve their identity.

Replaying a coffee-shop scenario should still be the same coffee-shop scenario.

Replay must keep:

- Same business
- Same core challenge
- Same client
- Same scenario context
- Same major goal
- Same starting assumptions

What may change:

- Player strategy
- Randomness
- Events
- Outcome
- Available career upgrades if replay rules allow

Replay should not randomly substitute a different industry.

---

# 6. Scenario Starting State

Each scenario should define a clear starting state.

Possible fields:

- Business size
- Customer count
- Brand awareness
- Reputation
- Marketing budget
- Revenue baseline
- Current campaign performance
- Existing problems
- Market size
- Competition level
- Client trust

Starting values should be stored in structured data.

---

# 7. Scenario Objectives

Each scenario should define one or more objectives.

## Primary Objective

Required to pass.

Examples:

- Acquire 40 new customers
- Reduce CAC below $30
- Increase qualified leads by 25%
- Reach positive ROAS
- Stabilize a failing campaign

## Secondary Objectives

Optional.

Examples:

- Stay under budget
- Avoid hints
- Maintain brand reputation
- Exceed target by 15%
- Complete before deadline

---

# 8. Objective Quality

Objectives should be:

- Measurable
- Understandable
- Relevant to the lesson
- Achievable
- Not trivial

A player should know what success means before launching the campaign.

---

# 9. Constraints

Constraints are central to realistic scenarios.

Examples:

- Budget cap
- Discount limit
- Prohibited channels
- Required geography
- Brand tone
- Time limit
- Audience restrictions
- Compliance requirement

Constraints create tension.

They should not feel arbitrary.

---

# 10. Constraint Sources

Constraints should usually come from the story.

Examples:

Client:

"We are not discounting more than 10%."

Finance:

"You have $5,000 for the month."

Brand:

"We cannot position ourselves as cheap."

This makes the rules feel like business reality.

---

# 11. Hidden vs Visible Problems

Early scenarios should clearly identify the core issue.

Mid-game scenarios may hide part of the problem.

Late-game scenarios may require diagnosis.

Example progression:

Early:

"Your ads are reaching the wrong audience."

Mid:

"Traffic is strong, but sales are weak."

Late:

Provide the raw data only.

The player must diagnose the issue.

---

# 12. Scenario Fairness

A scenario must not require knowledge the player has never been taught.

Allowed difficulty:

- Combining known concepts
- Hiding obvious answers
- Increasing uncertainty
- Adding time pressure

Not allowed:

- Requiring unknown mechanics
- Testing unexplained metrics
- Punishing players for information they could not know

---

# 13. Information Availability

All information required to solve the scenario should exist somewhere accessible.

Possible locations:

- Business brief
- Analytics
- Customer data
- Mentor notes
- Campaign history
- Client dialogue
- Market research

The player may need to find it.

They should not need to guess blindly.

---

# 14. Scenario Brief Structure

Each scenario should include:

## Summary

Short description of the business problem.

## Business

Current business state.

## Goal

What must be accomplished.

## Budget

Available marketing spend.

## Time

Scenario duration.

## Constraints

Rules and limitations.

## Available Channels

What the player may use.

## Customer Segments

Who may be targeted.

## Mentor

Who is available.

## Risk

Potential consequences.

---

# 15. Scenario Difficulty Rating

Each scenario should have a difficulty level.

Possible internal scale:

1. Tutorial
2. Beginner
3. Developing
4. Intermediate
5. Advanced
6. Expert
7. Guru

Difficulty affects:

- Mentor help
- Number of variables
- Randomness
- Competition
- Consequences
- Data complexity

---

# 16. Scenario Prerequisites

Some scenarios should require:

- Career level
- Skill level
- Reputation
- Previous arc completion
- Mentor relationship
- Industry experience

Prerequisites should prevent the player from entering scenarios they are not prepared for.

---

# 17. Branching Scenario Paths

Not every player should see the same career.

After certain milestones, the game should present choices.

Example:

After local-business success:

- SaaS growth path
- Ecommerce path
- Turnaround path

Choosing one should change:

- Available scenarios
- Mentors
- Skills
- Future job offers

---

# 18. Branch Persistence

Career choices should persist.

If the player chooses a SaaS role, they should not instantly jump into every unrelated path.

Other paths may reappear later through:

- Referrals
- Career changes
- Reputation growth

---

# 19. Scenario Failure Branches

Failure may create alternate scenarios.

Example:

A failed brand campaign may unlock:

**Brand Recovery**

A lost client may unlock:

**Reputation Repair**

This turns failure into gameplay.

---

# 20. Recovery Scenario Design

Recovery scenarios should:

- Acknowledge prior failure
- Use reduced resources
- Increase pressure
- Provide a realistic path back

They should not feel like simple retries.

---

# 21. Turnaround Scenario Structure

Turnaround scenarios should include:

## Historical Data

- Previous campaigns
- Budget waste
- Declining metrics
- Customer changes

## Existing Problems

Some may be obvious.

Others may be hidden.

## Immediate Goal

Stop the decline.

## Secondary Goal

Stabilize performance.

## Long-Term Goal

Return to sustainable growth.

---

# 22. Turnaround Difficulty

Early turnaround:

- Mentor identifies likely problems

Mid turnaround:

- Mentor narrows the search

Late turnaround:

- Player gets data only

---

# 23. Client Personality

Scenario data should define client personality.

Possible traits:

- Conservative
- Aggressive
- Impatient
- Brand-focused
- Price-sensitive
- Data-driven
- Emotional

Client personality affects:

- Dialogue
- Constraints
- Trust
- Reaction to outcomes

---

# 24. Client Accuracy

Clients may be:

- Correct
- Partially correct
- Misguided
- Wrong

Early clients should usually be helpful.

Advanced clients may misdiagnose problems.

---

# 25. Competitor Profiles

Scenarios may include competitors.

Competitor data may include:

- Brand strength
- Price
- Market share
- Marketing intensity
- Channel strength
- Reputation

Later scenarios may allow competitors to react dynamically.

---

# 26. Fictional Brand Policy

All companies and competitors in the core game should be fictional unless legally cleared.

The game may include brands inspired by real market archetypes.

Example:

A dominant national coffee chain may resemble a real market leader without copying its name, logos, or protected branding.

---

# 27. Scenario Random Events

Each scenario may define an event pool.

Possible event types:

- Positive
- Negative
- Neutral
- Opportunity
- Crisis

Events may be weighted by difficulty.

---

# 28. Event Eligibility

Not all events should occur in all scenarios.

Example:

A snowstorm may matter for a local coffee shop.

It should not automatically affect a global SaaS business in the same way.

Events must match scenario context.

---

# 29. Scenario Narrative Beats

Each scenario may include narrative events.

Examples:

- Client meeting
- Mentor comment
- Competitor announcement
- Customer feedback
- Promotion discussion

These should react to gameplay when possible.

---

# 30. Scenario Outcomes

A scenario may end in:

- Exceptional success
- Success
- Narrow success
- Near miss
- Failure
- Major failure
- Catastrophic failure

Outcome tier affects:

- Rewards
- Reputation
- Story
- Next scenario

---

# 31. Scenario Rewards

Rewards may include:

- XP
- Mastery
- Reputation
- Salary increase
- Skill points
- Achievements
- Trophies
- Job offers
- Mentor respect

Rewards should match difficulty.

---

# 32. Scenario Consequences

Consequences may include:

- Reputation loss
- Client trust loss
- Reduced budget
- Career stress
- Lost opportunity
- Recovery scenario

Consequences should match severity.

---

# 33. Scenario Completion History

The game should record:

- Outcome
- Score
- Strategy summary
- Hints used
- Major events
- Date completed
- Best result

This supports replay and career history.

---

# 34. Scenario Scoring

Scoring may include:

- Goal performance
- Budget efficiency
- Constraint compliance
- Strategy quality
- Adaptation
- Hint usage

Score should not be the only progression factor.

---

# 35. Scenario Data Model

Scenario definitions should be stored as structured data.

Example fields:

- scenario_id
- business_id
- arc_id
- title
- description
- difficulty
- prerequisites
- objectives
- constraints
- customer_segments
- available_channels
- starting_state
- event_pool
- mentor_ids
- rewards
- failure_rules
- next_scenarios

Avoid hardcoding scenario logic into UI components.

---

# 36. Content Authoring

New scenarios should be addable primarily through data and content files.

Ideal workflow:

1. Define business
2. Define customer segments
3. Define objectives
4. Define constraints
5. Define available channels
6. Define events
7. Define narrative beats
8. Define rewards
9. Validate against simulation engine

---

# 37. AI-Assisted Scenario Creation

AI may assist developers with:

- Drafting scenarios
- Generating fictional businesses
- Updating benchmark assumptions
- Creating dialogue variants

AI should not be required during normal gameplay.

Generated scenarios must be reviewed before shipping.

---

# 38. Scenario Freshness

Marketing assumptions should be periodically reviewed.

Scenario metadata may include:

- Date created
- Date reviewed
- Benchmark version
- Content version

This allows updates without redesigning the engine.

---

# 39. Vertical Slice Scenario Arc

The first vertical slice should include one connected coffee-shop arc.

Recommended:

## Scenario 1: First Customers

Teach:

- Audience targeting
- Basic budget

## Scenario 2: Morning Rush

Teach:

- Channel fit
- Offer selection

## Scenario 3: Growing Pains

Teach:

- Reduced guidance
- Basic analytics
- Simple random event

The same business should visibly grow.

---

# 40. Future Scenario Examples

Future business arcs may include:

## SaaS Startup

Concepts:

- Trials
- CAC
- LTV
- Churn
- Search intent

## Ecommerce Brand

Concepts:

- Product margins
- Retargeting
- Seasonal demand
- Cart conversion

## Local Contractor

Concepts:

- Lead quality
- Geography
- Direct outreach
- Search ads

## Failing Retail Business

Concepts:

- Turnaround
- Brand damage
- Budget triage
- Customer recovery

---

# 41. Scenario Anti-Patterns

Avoid:

- Pure quizzes
- Fake choices
- One obvious correct button
- Unexplained failure
- Random industry swaps on replay
- Scenarios requiring untaught mechanics
- Long exposition before gameplay

---

# 42. Scenario System Success Criteria

The scenario system is successful when:

1. Scenarios feel like real marketing problems.
2. Business arcs create continuity.
3. Replay preserves scenario identity.
4. Different industries feel different.
5. Failure creates meaningful consequences.
6. Branches support replayability.
7. Scenario data is easy to author.
8. The simulation engine can explain outcomes.
9. New content can be added without major code changes.
10. Players learn through application.

The ultimate scenario goal is:

**Give the player believable marketing problems worth solving.**
