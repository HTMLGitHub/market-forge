# Market Forge Simulation Engine

## Purpose of This Document

This document defines the core simulation logic that determines what happens when the player runs a marketing campaign in Market Forge.

The simulation engine should be:

- Realistic enough to teach transferable marketing instincts
- Predictable enough that player decisions matter
- Random enough that outcomes are not guaranteed
- Explainable enough that post-campaign feedback can identify why something happened
- Modular enough to support many industries and scenarios
- Independent from the user interface

This document should be treated as a source of truth for simulation behavior.

---

# 1. Core Simulation Philosophy

The simulation should not use one hidden success score.

Campaign outcomes should emerge from multiple interacting factors.

A campaign may succeed because:

- The right audience was targeted
- The right channel was used
- The offer was strong
- The timing was good
- The creative fit the audience
- The budget was appropriate
- Competition was weak
- Market demand was strong

A campaign may fail because one or more of those conditions were poor.

The engine must preserve this principle:

**Good strategy improves the odds of success but does not guarantee it.**

Likewise:

**Bad strategy reduces the odds of success but does not guarantee failure.**

---

# 2. Simulation Engine Separation

The simulation engine should be independent from the presentation layer.

The engine should receive structured inputs such as:

- Scenario state
- Business state
- Customer segments
- Campaign configuration
- Channel configuration
- Market conditions
- Player skill modifiers
- Random seed

The engine should return structured outputs such as:

- Reach
- Impressions
- Clicks
- Leads
- Customers
- Revenue
- Spend
- CAC
- ROAS
- Conversion rate
- Segment performance
- Event effects
- Attribution notes
- Confidence/explanation data

React or any other UI framework should display the result but should not calculate core campaign outcomes.

---

# 3. Deterministic Seeds

The simulation should support random seeds.

A seed should allow:

- Reproducible tests
- Replaying bugs
- Scenario debugging
- Balance testing

Normal player sessions may use fresh seeds.

Automated tests should use fixed seeds.

---

# 4. Business State

Each business should have a structured state.

Possible fields include:

- Industry
- Business size
- Market size
- Brand awareness
- Brand reputation
- Price level
- Product quality
- Customer satisfaction
- Existing customer base
- Geographic reach
- Historical performance
- Marketing maturity
- Competitive position

The business state affects campaign performance.

---

# 5. Customer Segments

Each scenario should define one or more customer segments.

Possible segment properties:

- Population size
- Awareness level
- Purchase intent
- Price sensitivity
- Brand preference
- Channel affinity
- Need strength
- Purchase frequency
- Geographic relevance
- Income range
- Age range
- Customer lifetime value
- Conversion tendency

The engine should evaluate performance by segment.

---

# 6. Audience Fit

Audience fit represents how well the campaign matches the chosen customer segment.

Possible inputs:

- Product relevance
- Need strength
- Price fit
- Offer fit
- Message fit
- Channel fit
- Geographic fit

Audience fit should strongly affect:

- Click-through rate
- Conversion rate
- Lead quality
- Customer value

A campaign targeted at the wrong segment may still get clicks but should often convert poorly.

---

# 7. Channel Fit

Each marketing channel should have distinct behavior.

Channel configuration may include:

- Typical speed
- Typical cost
- Audience strengths
- Audience weaknesses
- Attribution delay
- Conversion tendencies
- Saturation behavior
- Minimum useful budget
- Scaling limits

Channels should not differ only cosmetically.

---

# 8. Social Media Advertising

Typical characteristics:

- Fast reach
- Strong audience targeting
- Moderate purchase intent
- Creative-sensitive
- Useful for awareness and discovery
- Can fatigue with repeated exposure

Key simulation factors:

- Audience match
- Creative quality
- Frequency
- Budget
- Brand awareness
- Offer quality

---

# 9. Search Advertising

Typical characteristics:

- High purchase intent
- Keyword competition
- Cost-per-click pressure
- Strong conversion potential
- Limited by search volume

Key simulation factors:

- Search intent
- Keyword relevance
- Competition
- Ad quality
- Landing-page relevance
- Budget

---

# 10. Email Marketing

Typical characteristics:

- Requires an existing list
- Low marginal cost
- Strong for retention
- Strong for repeat sales
- Sensitive to list quality
- Sensitive to frequency

Key simulation factors:

- List quality
- Segmentation
- Subject line
- Offer
- Send frequency
- Customer relationship

---

# 11. SEO and Content

Typical characteristics:

- Slow
- Compounding
- Strong long-term value
- Highly dependent on relevance and competition
- Does not produce instant results

Key simulation factors:

- Content quality
- Search intent
- Competition
- Domain/business authority
- Time
- Consistency

SEO should build over simulated time.

---

# 12. Local and Direct Outreach

Typical characteristics:

- Strong geographic relevance
- Useful for local services
- Can have high effort cost
- May produce direct response
- Highly dependent on message quality

Key simulation factors:

- Geographic match
- Offer relevance
- Contact quality
- Business type
- Message quality
- Local reputation

---

# 13. Offer Strength

The offer should be evaluated independently from the marketing channel.

Possible offer dimensions:

- Value
- Price
- Urgency
- Relevance
- Credibility
- Risk reduction
- Differentiation

A strong offer improves conversion.

A poor offer should not be rescued by good advertising indefinitely.

---

# 14. Creative Quality

Creative quality may include:

- Clarity
- Relevance
- Audience fit
- Tone
- Credibility
- Call to action
- Emotional appeal
- Brand alignment

Creative quality should influence:

- Engagement
- Click-through rate
- Conversion

It should not override poor targeting or bad product fit.

---

# 15. Custom Player-Written Creative

Player-written creative may be scored using:

- Rule-based evaluation
- Precomputed models
- Optional AI evaluation

Live AI should not be required for normal gameplay.

If AI is unavailable, the game should still function.

Possible fallback:

- Keyword rules
- Tone rules
- Length rules
- Scenario-specific scoring criteria
- Message-component selection

---

# 16. Budget

Budget affects:

- Reach
- Impression volume
- Data volume
- Total conversions
- Saturation

Higher budget should not always scale linearly.

Possible effects of excessive spend:

- Audience saturation
- Higher marginal CPC
- Lower incremental conversion
- Ad fatigue

The game should teach diminishing returns.

---

# 17. Minimum Useful Spend

Some channels should require enough budget to produce meaningful data.

A very small budget may generate:

- Unstable metrics
- High uncertainty
- Insufficient sample size

The game should explain when results are unreliable.

---

# 18. Timing

Timing should affect outcomes.

Possible timing factors:

- Day of week
- Time of day
- Season
- Holiday
- Business hours
- Product seasonality
- Buying cycle

Early scenarios should keep timing simple.

Later scenarios may make timing strategically important.

---

# 19. Market Demand

Market demand should vary.

Possible states:

- Weak
- Normal
- Strong
- Surging
- Declining

Demand affects:

- Conversion probability
- Competition
- Available volume
- Price sensitivity

---

# 20. Competition

Competitors should influence outcomes.

Possible competitor effects:

- Higher ad costs
- Reduced market share
- Increased customer expectations
- Promotional pressure
- Brand comparison

Later scenarios may include active competitor responses.

---

# 21. Brand Awareness

Brand awareness affects:

- Click likelihood
- Trust
- Conversion
- Direct traffic
- Email response

New businesses should usually begin with low awareness.

Repeated successful campaigns may increase awareness.

---

# 22. Brand Reputation

Reputation affects customer trust.

High reputation may improve:

- Conversion
- Referral likelihood
- Retention

Poor reputation may reduce performance.

Negative events may damage reputation.

---

# 23. Customer Satisfaction

Customer satisfaction may affect:

- Repeat purchases
- Reviews
- Referrals
- Email response
- Long-term value

Marketing should not be able to permanently compensate for a poor customer experience.

---

# 24. Price Sensitivity

Customer segments should react differently to price.

A campaign may fail because:

- The wrong segment was targeted
- The offer was priced poorly
- The audience viewed the product as too expensive
- Heavy discounts damaged premium positioning

---

# 25. Lead Quality

Not all leads are equal.

Lead quality should influence:

- Conversion
- Future value
- Sales efficiency

Cheap leads may be poor leads.

This is an important teaching concept.

---

# 26. Conversion Funnel

The engine should support a basic funnel.

Possible stages:

1. Impression
2. Click/visit
3. Lead
4. Customer
5. Repeat customer

Different campaigns may skip stages.

Example:

Local direct-response campaign may produce:

Impression -> Customer

SaaS may use:

Impression -> Visit -> Trial -> Paid customer

---

# 27. Funnel Stage Probabilities

Each funnel stage should use probability ranges affected by:

- Audience fit
- Channel fit
- Creative
- Offer
- Brand
- Market conditions
- Competition
- Player skill
- Random variation

---

# 28. Core Metrics

The engine should calculate metrics such as:

- Impressions
- Reach
- Clicks
- CTR
- CPC
- Leads
- Lead conversion rate
- Customers
- Customer conversion rate
- Spend
- Revenue
- CAC
- ROAS
- Customer lifetime value
- Profit contribution

Not every metric needs to be visible early.

---

# 29. Real-World Benchmarks

Default ranges should be informed by real-world marketing benchmarks.

Benchmarks may vary by:

- Industry
- Channel
- Business size
- Customer type
- Geographic market

Benchmarks should be updated periodically outside normal gameplay.

The game may adjust them for balance.

---

# 30. Benchmark Freshness

Benchmark data should include metadata such as:

- Source category
- Date updated
- Industry
- Channel
- Confidence

The game should not need live internet access to retrieve benchmarks during a campaign.

---

# 31. Noise and Uncertainty

Real marketing data is noisy.

The engine should include controlled variance.

Variance may affect:

- Daily click volume
- Conversion rate
- CPC
- Lead quality
- Event timing

Variance should increase in:

- Small campaigns
- Small audiences
- Short time windows

Larger sample sizes should produce more stable results.

---

# 32. Sample Size

Sample size should affect confidence.

A campaign with:

- 50 impressions

should be less reliable than one with:

- 50,000 impressions

The game should teach players not to overreact to tiny datasets.

---

# 33. Campaign Learning Period

Some campaigns may have a learning period.

During this period:

- Performance may fluctuate
- Metrics may be unstable
- Premature changes may hurt performance

This should be used carefully and explained before it becomes important.

---

# 34. Saturation

Repeated exposure to the same audience should reduce performance over time.

Possible effects:

- Lower CTR
- Higher CPC
- Lower conversion
- Increased fatigue

This teaches audience saturation and creative fatigue.

---

# 35. Creative Fatigue

A creative asset may lose effectiveness after repeated exposure.

The player may need to:

- Refresh creative
- Change message
- Expand audience

---

# 36. Attribution

Later scenarios may introduce attribution uncertainty.

Examples:

- Customer sees social ad but converts through search
- Email assists a later purchase
- SEO generates first contact

Early game should keep attribution simple.

Advanced game may expose multi-touch complexity.

---

# 37. Random Events

The simulation may apply random events.

Each event should define:

- Trigger probability
- Duration
- Affected metrics
- Severity
- Visibility

Examples:

- Competitor discount
- Viral mention
- Negative review
- Seasonal demand spike
- Platform cost increase

---

# 38. Event Fairness

Random events must not completely override strategy except in rare late-game scenarios.

The game should avoid:

"Perfect campaign -> random event -> automatic failure."

Instead, events should modify conditions.

---

# 39. Player Skill Modifiers

Player skills may improve simulation outcomes.

Skill modifiers should be modest.

Examples:

- Better targeting efficiency
- Better forecast confidence
- Reduced execution errors
- Better creative evaluation

Skills should not create guaranteed wins.

---

# 40. Execution Errors

Execution errors are separate from strategy quality.

Possible errors:

- Wrong schedule
- Wrong audience
- Wrong budget
- Wrong creative

Execution error probability may be affected by:

- Stress
- Fatigue
- Equipment
- Player upgrades

These errors must be clearly logged.

---

# 41. Strategy Score

The engine may internally calculate a strategy quality score.

This score should not directly equal success.

It may combine:

- Audience fit
- Channel fit
- Offer
- Creative
- Budget
- Timing
- Constraints

It is primarily used for:

- Evaluation
- Post-campaign explanation
- Mastery scoring

---

# 42. Luck Score

The engine may also calculate a luck/variance score.

This helps distinguish:

- Good strategy + bad luck
- Bad strategy + good luck

The luck score should not necessarily be shown numerically to beginners.

---

# 43. Constraint Compliance

The engine should track whether the player respected scenario constraints.

Examples:

- Budget limit
- Discount cap
- Allowed channels
- Geographic restrictions
- Brand requirements

Constraint violations affect:

- Client trust
- Scenario rating
- Reputation

---

# 44. Scenario Goals

Each scenario should define success criteria.

Possible goals:

- Revenue
- Leads
- Customers
- CAC
- ROAS
- Conversion
- Brand awareness
- Market share

Goals may be:

- Hard minimum
- Target
- Stretch target

---

# 45. Success Probability

The engine should never expose a simple exact success probability to the player.

It may internally calculate expected outcome ranges.

Player-facing forecasts should be approximate.

Example:

Expected customers:

**20-35**

Confidence:

**Moderate**

---

# 46. Forecasting

Forecast quality may improve with player skills.

Beginner forecast:

- Wide range
- Simple explanation

Advanced forecast:

- Narrower range
- Segment detail
- Scenario comparisons

---

# 47. Post-Campaign Explanation Data

Every simulation should produce explanation metadata.

Possible fields:

- strongest_positive_factor
- strongest_negative_factor
- major_random_event
- strategy_quality
- execution_quality
- luck_direction
- constraint_violations
- improvement_suggestions

This data feeds the mentor debrief.

---

# 48. Explainability

The engine must be able to answer:

- Why did clicks increase?
- Why did conversion drop?
- Why was CAC high?
- Why did revenue miss target?
- Did luck matter?
- What should the player have changed?

If the engine cannot explain a result, the result should be considered suspect.

---

# 49. Industry Profiles

Each industry should define different defaults.

Example profiles:

## Coffee Shop

- Local market
- Repeat purchases
- High geographic importance
- Low average order value

## SaaS

- Longer funnel
- Trials
- Recurring revenue
- Higher LTV
- Churn

## Ecommerce

- Product margins
- Shipping
- Retargeting
- Seasonal demand

Industry profiles should reuse the core engine.

---

# 50. Scenario Overrides

Scenarios may override engine defaults.

Example:

A premium coffee brand may have:

- High price
- Strong brand reputation
- Low discount tolerance

Scenario data should modify values, not require custom code.

---

# 51. Data-Driven Design

Simulation rules should be data-driven.

Avoid hardcoding scenarios into UI components.

Use structured data for:

- Businesses
- Segments
- Channels
- Benchmarks
- Goals
- Events
- Constraints

This allows new content without changing core code.

---

# 52. Testing Requirements

The simulation engine should have automated tests.

Tests should cover:

- Metric calculations
- Funnel math
- Budget limits
- Deterministic seeds
- Channel differences
- Segment differences
- Constraint violations
- Random event application
- Explainability metadata

---

# 53. Balance Testing

Balance should be tested through large automated runs.

Example:

Run the same scenario thousands of times with different strategies.

Check:

- Win rates
- Outcome distributions
- Whether optimal strategies dominate
- Whether bad strategies occasionally succeed
- Whether randomness is excessive

---

# 54. Anti-Exploit Rules

The engine should prevent trivial exploits.

Examples:

- Infinite free traffic
- Negative spend
- Impossible budgets
- Repeated instant campaign restarts
- Farming rewards

---

# 55. Vertical Slice Simulation Scope

The first vertical slice should support:

- One coffee shop
- Several customer segments
- Social ads
- Search ads
- Local/direct outreach
- Basic budget allocation
- Basic offer choice
- Basic creative choice
- Simulated days
- Reach
- Clicks
- Customers
- Revenue
- Spend
- CTR
- CAC
- ROAS
- Random variation
- Post-campaign explanation

Do not build the entire advanced simulation before the vertical slice is fun.

---

# 56. Simulation Success Criteria

The simulation engine is successful when:

1. Different strategies produce meaningfully different results.
2. Better strategies usually outperform worse strategies.
3. Outcomes are not fully deterministic.
4. Randomness does not make decisions irrelevant.
5. Channels feel different.
6. Industries can behave differently.
7. Results are explainable.
8. The engine is testable.
9. Scenarios are data-driven.
10. Players can build real marketing intuition.

The ultimate simulation goal is:

**Make the player think like a marketer, not like someone trying to discover the hidden game formula.**
