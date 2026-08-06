# Market Forge UI/UX

## Purpose of This Document

This document defines the visual and interaction philosophy for Market Forge Version 1.

The interface must support two goals at the same time:

1. Feel unmistakably like a game.
2. Make real marketing information understandable to a beginner.

Market Forge should not look like a spreadsheet, admin dashboard, or online course with decorative graphics.

The business world, characters, progression, campaigns, and consequences should all feel alive.

---

# 1. Platform

Version 1 is desktop-first.

Primary targets:

- macOS
- Windows
- Modern desktop browsers if delivered as a web application

Version 1 does not need to optimize for:

- Phones
- Tablets
- Touch-first interaction

The architecture should avoid unnecessary barriers to future responsive support.

---

# 2. Game Feel

The player should immediately understand that Market Forge is a game.

The UI should include:

- Animated feedback
- Character portraits
- Business scenes
- Progress indicators
- Rewards
- Achievements
- Career titles
- Scenario transitions
- Visual business growth
- Interactive campaign controls

The marketing systems should remain clear and readable.

---

# 3. Visual Direction

Recommended direction:

- Modern 2D management/tycoon game
- Polished desktop interface
- Stylized rather than photorealistic
- Clean readable typography
- Business environments with personality
- Cards and panels layered over game scenes
- Light animation and motion
- Strong visual hierarchy

Avoid:

- Terminal-like interfaces
- Pure spreadsheet presentation
- Dense enterprise dashboards
- Excessive realism that makes art production difficult
- Full 3D unless future requirements justify it

---

# 4. Primary Navigation

The main game shell should provide easy access to:

- Current Business
- Campaigns
- Analytics
- Market Research
- Career
- Mentor
- Achievements
- Personal Finances
- Settings

Navigation should be discoverable without overwhelming beginners.

---

# 5. Main Business View

The main business screen acts as the player's home base.

It should show:

- Current business
- Visual business scene
- Current scenario
- Marketing budget
- Business health
- Active campaigns
- Key alerts
- Client/founder status
- Time/calendar

Physical businesses should show visible activity.

Examples:

Coffee shop:

- Customers entering
- Line length
- Seating activity
- Store improvements
- Additional locations

Digital businesses should use appropriate visual metaphors.

Examples:

SaaS company:

- Office activity
- Customer map
- Subscription counter
- User activity
- Growth charts
- Support queue

---

# 6. Visual Business Growth

When business growth can reasonably be shown visually, it should be.

Examples:

Tiny coffee shop:

- Small storefront
- Few customers
- Basic signage

Growing shop:

- Busier floor
- Better decor
- More equipment

Regional brand:

- Multiple locations
- Larger visual footprint
- More customer activity

Growth should feel rewarding.

---

# 7. Campaign Builder

The campaign builder should be one of the central interfaces.

Early game should show only the controls the player currently understands.

Beginner controls:

- Channel
- Audience
- Budget
- Offer

Later controls may include:

- Duration
- Geography
- Campaign objective
- Creative
- CTA
- Segmentation
- Testing
- Budget allocation

Locked controls may be visible but should explain when they unlock.

---

# 8. Campaign Builder Flow

Recommended flow:

1. Choose objective
2. Choose channel
3. Choose audience
4. Set budget
5. Choose offer
6. Choose or create messaging
7. Review campaign
8. Launch

The player should always be able to move backward before launch.

---

# 9. Pre-Launch Review

Before a campaign launches, show a clear summary.

Include:

- Goal
- Channel
- Audience
- Budget
- Offer
- Creative
- Duration
- Constraints

Explicit rule violations should be highlighted.

Strategically poor but valid choices should not be automatically flagged.

---

# 10. Analytics Screen

The analytics screen should grow in complexity with the player.

Early game:

- People reached
- Clicks
- Customers
- Money spent
- Revenue

Later:

- CTR
- CPC
- CPM
- CAC
- ROAS
- Conversion rate
- LTV
- Segment performance

Charts should be readable and interactive.

---

# 11. Marketing Term Help

Every advanced metric should support a small information control.

Example:

`CAC ⓘ`

Opening the information control may show:

- Full name
- Plain-English definition
- Why it matters
- Basic interpretation

This information remains available throughout the game.

---

# 12. Mentor Dialogue

Mentors should use character-focused dialogue panels.

Possible elements:

- Portrait
- Name
- Specialty
- Relationship indicator
- Dialogue
- Response choices
- Request Hint button

Mentor interactions should feel like conversations, not documentation popups.

---

# 13. Client and Founder Dialogue

Client dialogue should visually distinguish clients from mentors.

The player should understand:

- Client is responsible for the business.
- Mentor is an external advisor.

Client screens may show:

- Portrait
- Role
- Trust
- Current request
- Constraints
- Mood/reaction

---

# 14. Hints UI

The hint system should clearly show escalating cost.

Example:

First Hint:
FREE

Second Hint:
1 Hint Coin
Mastery impact: Small

Third Hint:
1 Hint Coin
Mastery impact: Moderate

The game should never hide the consequence of requesting a hint.

---

# 15. Calendar and Time Controls

The game should display simulated time clearly.

Possible controls:

- Advance 1 Day
- Advance 3 Days
- Advance to Checkpoint

During time advance, the UI should visually show activity.

Avoid making time progression feel like an instant spreadsheet recalculation.

---

# 16. Campaign Activity Feedback

While campaigns run, show:

- Metric changes
- Notifications
- Customer activity
- Business effects
- Random events
- Client messages

Animation should support comprehension.

It should not delay gameplay unnecessarily.

---

# 17. Random Event Presentation

Random events should be noticeable.

Example:

**Competitor Launches 20% Discount**

Possible effects:

- Increased CPC
- Reduced conversion
- Client concern

The UI should show:

- What happened
- What is known
- Whether action is possible

It should not immediately explain the optimal response.

---

# 18. Post-Campaign Debrief

The debrief screen is a major learning interface.

Recommended sections:

- Final result
- Goal comparison
- Key metrics
- What went well
- What went wrong
- Luck/events
- Mentor analysis
- Rewards
- Mastery
- Achievements

The player should leave knowing why the campaign behaved as it did.

---

# 19. Campaign Result Visualization

Use visual summaries.

Examples:

- Goal meter
- Revenue chart
- Funnel
- Audience performance
- Budget breakdown

Avoid massive data tables unless later difficulty requires them.

---

# 20. Career Profile

The career profile should feel like an RPG character sheet.

Display:

- Player name
- Avatar
- Career title
- Level
- Reputation
- Salary
- Skills
- Specializations
- Achievements
- Trophies
- Mentor relationships
- Client relationships
- Career history

---

# 21. Skill Interface

Skills should be grouped logically.

Examples:

Paid Media:
- Search
- Social

Owned Media:
- Email
- CRM

Organic:
- SEO
- Content

Strategy:
- Analytics
- Brand
- Growth

The player should be able to understand:

- Current level
- Progress
- Benefits
- Next unlock

---

# 22. Achievement Presentation

Achievements should feel rewarding.

When earned:

- Short animation
- Title
- Description
- Reward

Avoid interrupting active campaign decisions with long achievement sequences.

---

# 23. Trophy Room

Major trophies may be displayed in a dedicated career area.

Examples:

- Completed business arcs
- Major turnaround wins
- Career milestones
- Retirement awards

This supports RPG-style progression.

---

# 24. Personal Finance Screen

The player's personal finances should remain visually separate from client budgets.

Display:

- Salary
- Taxes
- Housing
- Food
- Transportation
- Utilities
- Discretionary funds

The player may purchase:

- Equipment
- Training
- Lifestyle upgrades
- Hint coins

Never confuse personal money with campaign money.

---

# 25. Upgrade UI

Upgrades should show benefits and tradeoffs.

Example:

## Better Apartment

Monthly Cost:
+$600

Benefits:
- Stress reduction
- Improved recovery

The player should understand both upside and downside before purchasing.

---

# 26. Job Offer Screen

When career branches appear, job offers should be easy to compare.

Display:

- Company
- Industry
- Salary
- Stress
- Risk
- Growth opportunity
- Mentor support
- Reputation potential

This should feel like a meaningful game decision.

---

# 27. Relationship UI

Relationships may use:

- Trust meter
- Respect meter
- Relationship stage

Avoid exposing every hidden relationship number.

Some values may remain abstract.

---

# 28. Scenario Selection

Available scenarios should show:

- Business
- Title
- Difficulty
- Primary lesson
- Risk
- Potential rewards

Locked scenarios should explain requirements.

---

# 29. Replay UI

Completed scenarios should show:

- Best score
- Best rating
- Achievements earned
- Hints used
- Completion history

The player should be able to replay the exact scenario.

---

# 30. Story Presentation

Story should use:

- Character dialogue
- Scene changes
- Short narrative cards
- Environmental changes
- Messages

Avoid long walls of exposition.

Marketing gameplay should remain central.

---

# 31. Tone

The interface should support:

- Serious business consequences
- Friendly learning
- Humor
- Character personality

Humor should come from:

- Dialogue
- Situational comedy
- Visual details
- Fictional companies

Avoid offensive humor.

---

# 32. Accessibility

Version 1 should support basic accessibility.

Recommended:

- Scalable text
- Good contrast
- Keyboard navigation where practical
- Non-color-only status indicators
- Tooltips
- Clear labels

Do not rely entirely on animation to convey important information.

---

# 33. Sound

Sound is optional for the first vertical slice but desirable.

Possible sounds:

- Campaign launch
- Notifications
- Achievement unlock
- Business growth
- Failure
- Success

Background music should support focus.

---

# 34. Animation

Animation should make the game feel alive.

Use animation for:

- Customers
- Notifications
- Metric changes
- Scenario transitions
- Achievements
- Business upgrades

Avoid excessive motion.

---

# 35. Art Asset Strategy

Version 1 should use a style that can scale.

Avoid requiring hundreds of unique hand-drawn assets for the first build.

Recommended:

- Modular environments
- Reusable character components
- Reusable icons
- Reusable business props

---

# 36. Loading and Performance

The game should feel responsive.

Avoid:

- Long blocking animations
- Large unoptimized assets
- Recalculating simulation logic in UI components

Simulation and rendering should remain separated.

---

# 37. Save Feedback

Autosave should be visible but unobtrusive.

Example:

`Saved ✓`

Do not interrupt play with save dialogs.

---

# 38. Error Handling

Errors should be explained in plain English.

Example:

Instead of:

`SimulationEngineException`

Use:

`The campaign simulation could not complete. Your progress is safe. Try again.`

Developer logs may retain technical details.

---

# 39. Vertical Slice UI Scope

The first vertical slice should include:

- Main coffee-shop business view
- Scenario briefing
- Mentor dialogue
- Client dialogue
- Customer segments
- Campaign builder
- Simulated calendar
- Campaign results
- Analytics
- Post-campaign debrief
- Career profile
- Basic achievements
- Visible coffee-shop growth

Do not build every future screen before the loop is proven.

---

# 40. UI/UX Success Criteria

The UI is successful when:

1. A beginner understands what to do.
2. The game clearly feels like a game.
3. Marketing data remains readable.
4. The player can see business growth.
5. The player understands campaign consequences.
6. Mentor and client roles are clear.
7. Advanced information appears gradually.
8. Progress feels rewarding.
9. The interface supports learning without becoming a course.
10. Players want to keep interacting with the system.

The ultimate UI goal is:

**Make real marketing systems enjoyable to explore.**
