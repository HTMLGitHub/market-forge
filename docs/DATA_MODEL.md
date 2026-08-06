# Market Forge Data Model

## Purpose of This Document

This document defines the high-level data model for Market Forge Version 1.

The goal is to keep content, simulation state, career state, and UI state cleanly separated.

The data model should support:

- Data-driven scenarios
- Persistent careers
- Replayable scenarios
- Business arcs
- Marketing campaigns
- Customer segments
- Mentors
- Relationships
- Skills
- Achievements
- Save/load
- Future content expansion

Exact database implementation may change, but these conceptual entities should remain stable.

---

# 1. Data Model Principles

The data model should be:

- Modular
- Explicit
- Extensible
- Versionable
- Easy to test
- Easy to serialize
- Independent from UI components

Scenario content should be data, not hardcoded React logic.

Simulation inputs and outputs should be structured objects.

---

# 2. Main Entity Groups

Market Forge data should be organized into five groups:

## Content Data

Static or versioned game content.

Examples:

- Businesses
- Scenarios
- Channels
- Customer segment templates
- Mentors
- Events
- Achievements

## Career Data

Persistent player progression.

Examples:

- Career
- Skills
- Reputation
- Relationships
- Finances
- Unlocks

## Runtime Scenario Data

State for the currently active scenario.

Examples:

- Current business state
- Campaigns
- Metrics
- Events
- Client trust

## Simulation Data

Inputs and outputs from the simulation engine.

## Meta Data

Cross-career information.

Examples:

- Settings
- Trophy archive
- Completed careers
- Content version

---

# 3. Player Profile

Suggested fields:

- player_id
- display_name
- avatar_id
- created_at
- updated_at
- settings

The player's visible identity should remain lightweight.

---

# 4. Career

Suggested fields:

- career_id
- player_id
- status
- career_level
- career_title
- career_xp
- mastery_score
- reputation
- current_employer_id
- current_business_arc_id
- current_scenario_id
- salary
- stress
- job_satisfaction
- focus
- financial_pressure
- career_start_date
- simulated_date
- retirement_date
- created_at
- updated_at

Career status may include:

- active
- retired
- post_retirement
- completed

---

# 5. Career History

Suggested fields:

- career_history_id
- career_id
- event_type
- title
- description
- simulated_date
- related_business_id
- related_scenario_id
- metadata

Examples:

- promotion
- job_change
- firing
- major_success
- major_failure
- retirement

---

# 6. Career Skill

Suggested fields:

- career_skill_id
- career_id
- skill_id
- level
- xp
- invested_points
- last_updated

---

# 7. Skill Definition

Suggested fields:

- skill_id
- name
- category
- description
- max_level
- unlock_requirements
- benefit_config

Examples:

- paid_search
- social_ads
- seo
- email_crm
- analytics
- brand_strategy
- turnaround_marketing

---

# 8. Reputation

Global reputation may live directly on Career.

Optional specialized reputation should use a separate structure.

Suggested fields:

- career_reputation_id
- career_id
- reputation_type
- value

Examples:

- global
- saas
- ecommerce
- turnaround
- local_marketing

---

# 9. Mentor

Suggested fields:

- mentor_id
- name
- specialty
- archetype
- personality_traits
- portrait_asset
- description
- unlock_requirements
- dialogue_profile

---

# 10. Mentor Relationship

Suggested fields:

- mentor_relationship_id
- career_id
- mentor_id
- trust
- respect
- familiarity
- reliance
- friction
- relationship_stage
- unlocked
- last_interaction

---

# 11. Client / Founder

Suggested fields:

- client_id
- business_id
- name
- role
- personality_traits
- portrait_asset
- risk_tolerance
- brand_preferences
- dialogue_profile

---

# 12. Client Relationship

Suggested fields:

- client_relationship_id
- career_id
- client_id
- trust
- satisfaction
- history_summary
- active

---

# 13. Business

Suggested fields:

- business_id
- name
- industry_id
- business_type
- description
- default_brand_awareness
- default_brand_reputation
- default_customer_satisfaction
- default_price_position
- visual_theme
- content_version

---

# 14. Business Arc

Suggested fields:

- arc_id
- business_id
- title
- description
- stage_order
- prerequisite_rules
- completion_rules

An arc should reference ordered scenario IDs.

---

# 15. Business State

Runtime fields may include:

- business_state_id
- career_id
- business_id
- brand_awareness
- brand_reputation
- customer_satisfaction
- customer_count
- revenue_baseline
- market_share
- geographic_reach
- location_count
- financial_health
- custom_state

This state can carry across connected scenarios.

---

# 16. Industry

Suggested fields:

- industry_id
- name
- description
- default_funnel_type
- benchmark_profile_id
- event_profile_id
- industry_rules

Examples:

- coffee_shop
- saas
- ecommerce
- local_services

---

# 17. Scenario

Suggested fields:

- scenario_id
- arc_id
- business_id
- title
- description
- scenario_type
- difficulty
- stage_number
- prerequisites
- primary_objectives
- secondary_objectives
- constraints
- available_channel_ids
- customer_segment_ids
- mentor_ids
- client_id
- event_pool_id
- starting_state
- rewards
- failure_rules
- next_scenario_rules
- content_version

---

# 18. Scenario Run

Every play or replay should create a Scenario Run.

Suggested fields:

- scenario_run_id
- career_id
- scenario_id
- started_at
- completed_at
- random_seed
- status
- outcome_tier
- final_score
- mastery_score
- hints_used
- strategy_score
- luck_score
- execution_score
- result_summary

This preserves replay history.

---

# 19. Scenario Objective

Suggested structure:

- objective_id
- scenario_id
- objective_type
- target_value
- comparator
- required
- reward_modifier

Examples:

- customers >= 40
- cac <= 25
- roas >= 3

---

# 20. Scenario Constraint

Suggested structure:

- constraint_id
- scenario_id
- constraint_type
- value
- severity
- client_visible_message

Examples:

- max_budget
- max_discount
- prohibited_channel
- required_geography

---

# 21. Customer Segment

Suggested fields:

- segment_id
- scenario_id or template_id
- name
- description
- population_size
- awareness
- purchase_intent
- price_sensitivity
- brand_affinity
- channel_affinity
- need_strength
- purchase_frequency
- estimated_ltv
- demographic_metadata

---

# 22. Marketing Channel

Suggested fields:

- channel_id
- name
- channel_family
- description
- speed_profile
- cost_profile
- saturation_profile
- attribution_delay
- minimum_effective_budget
- scaling_profile
- benchmark_profile_id

---

# 23. Campaign

Suggested fields:

- campaign_id
- scenario_run_id
- channel_id
- objective_type
- target_segment_ids
- budget
- duration
- geography
- offer_id
- creative_id
- call_to_action
- status
- launch_date
- end_date

---

# 24. Campaign Adjustment

Suggested fields:

- adjustment_id
- campaign_id
- simulated_date
- adjustment_type
- previous_value
- new_value
- reason

This supports checkpoint history.

---

# 25. Offer

Suggested fields:

- offer_id
- scenario_id
- name
- description
- discount
- value_score
- urgency_score
- credibility_score
- brand_alignment
- custom_rules

---

# 26. Creative

Suggested fields:

- creative_id
- scenario_run_id
- type
- headline
- body
- call_to_action
- source
- evaluation_scores
- content_version

Source may include:

- predefined
- player_written
- generated

---

# 27. Campaign Metric Snapshot

Suggested fields:

- snapshot_id
- campaign_id
- simulated_date
- impressions
- reach
- clicks
- leads
- customers
- spend
- revenue
- ctr
- cpc
- cac
- roas
- conversion_rate
- metadata

Store snapshots when needed for charts and debriefs.

---

# 28. Simulation Result

Suggested fields:

- simulation_result_id
- campaign_id
- time_window
- random_seed
- input_snapshot
- output_snapshot
- explanation_metadata

---

# 29. Explanation Metadata

Suggested fields:

- strongest_positive_factor
- strongest_negative_factor
- strategy_quality
- execution_quality
- luck_direction
- major_events
- constraint_violations
- recommended_review_topics

This supports mentor debriefs.

---

# 30. Event Definition

Suggested fields:

- event_id
- name
- category
- description
- trigger_rules
- duration
- severity
- modifiers
- eligible_industries
- visible_to_player

---

# 31. Event Instance

Suggested fields:

- event_instance_id
- scenario_run_id
- event_id
- triggered_date
- end_date
- resolved
- applied_modifiers

---

# 32. Hint Usage

Suggested fields:

- hint_usage_id
- scenario_run_id
- mentor_id
- tier
- simulated_date
- coin_used
- money_cost
- mastery_penalty
- reward_penalty

---

# 33. Achievement Definition

Suggested fields:

- achievement_id
- name
- description
- category
- unlock_rules
- reward
- hidden

---

# 34. Career Achievement

Suggested fields:

- career_achievement_id
- career_id
- achievement_id
- unlocked_at
- related_scenario_run_id

---

# 35. Trophy Definition

Suggested fields:

- trophy_id
- name
- description
- tier
- unlock_rules
- visual_asset

---

# 36. Career Trophy

Suggested fields:

- career_trophy_id
- career_id
- trophy_id
- unlocked_at

---

# 37. Job Offer

Suggested fields:

- job_offer_id
- career_id
- employer_id
- role_title
- industry_id
- salary
- stress_profile
- mentor_support
- growth_potential
- risk
- reward_potential
- prerequisite_rules
- expires_on

---

# 38. Employer

Suggested fields:

- employer_id
- business_id
- name
- industry_id
- description
- culture_profile
- salary_profile
- stress_profile

---

# 39. Personal Finance State

Suggested fields:

- finance_state_id
- career_id
- cash
- salary
- taxes
- housing_cost
- food_cost
- transportation_cost
- utilities_cost
- insurance_cost
- discretionary_income
- hint_coins

---

# 40. Upgrade Definition

Suggested fields:

- upgrade_id
- name
- category
- purchase_cost
- recurring_cost
- benefits
- drawbacks
- unlock_requirements

Examples:

- better_computer
- better_apartment
- marketing_course

---

# 41. Career Upgrade

Suggested fields:

- career_upgrade_id
- career_id
- upgrade_id
- purchased_at
- active

---

# 42. Benchmark Profile

Suggested fields:

- benchmark_profile_id
- industry_id
- channel_id
- metric_ranges
- source_category
- reviewed_at
- confidence
- content_version

Benchmarks should be preloaded rather than fetched live during normal gameplay.

---

# 43. Save Game

If persistence uses a database, career entities already form the save state.

For local saves, serialize a structured Save Game object containing:

- schema_version
- player
- career
- business_states
- relationships
- skills
- finances
- achievements
- trophies
- scenario_runs
- active_scenario

---

# 44. Schema Versioning

Saved careers must include a schema version.

Migration logic should be planned from the beginning.

Do not assume save formats will never change.

---

# 45. Content Versioning

Scenarios, benchmarks, and business content should include content versions.

A career should record which content version was used where needed.

This supports future balance changes.

---

# 46. Database vs Local Storage

The domain model should not depend tightly on one persistence provider.

Possible Version 1 approach:

- Local-first save system for vertical slice
- Database-backed accounts later if needed

If Supabase or another backend is added, the domain model should remain the same.

---

# 47. Derived Data

Avoid storing values that can always be safely recalculated.

Example:

ROAS can be derived from revenue and spend.

However, snapshots may store derived metrics for historical accuracy and performance.

---

# 48. Validation

All scenario and campaign data should be validated.

Examples:

- Budget cannot be negative
- Scenario IDs must exist
- Required mentor must exist
- Customer segment weights must be valid
- Objectives must use supported metric types

Use schema validation.

---

# 49. Recommended Type Safety

Use TypeScript types or schemas for:

- Scenario
- Campaign
- Simulation input
- Simulation output
- Career state
- Save game
- Event definitions

Runtime validation should be considered for external or authored data.

---

# 50. Vertical Slice Minimum Data Model

The first playable slice needs only:

- Player
- Career
- Mentor
- Mentor relationship
- Business
- Business state
- Business arc
- Scenario
- Scenario run
- Customer segment
- Channel
- Campaign
- Campaign metrics
- Event
- Hint usage
- Achievement
- Save state

Do not build unused future tables before they are necessary.

---

# 51. Data Model Success Criteria

The data model is successful when:

1. New scenarios can be added mostly through data.
2. UI components do not contain business rules.
3. Simulation inputs are explicit.
4. Careers can be saved and restored.
5. Scenario replay history is preserved.
6. Relationships persist.
7. Content can be versioned.
8. New industries can extend the same model.
9. Automated tests can construct scenarios easily.
10. Future architecture changes do not require rewriting the game design.

The ultimate data-model goal is:

**Keep Market Forge expandable without turning the codebase into scenario-specific spaghetti.**
