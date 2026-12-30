---
name: realos-market-and-revenue-intel
description: Execute hyperlocal Market & Buyer Intelligence (Sale or Rent comparators with Carpet Area benchmarks) and Revenue Goal Reverse-Funnel Strategy using safe async wait_for_task polling.
---

# Real-OS Market Intelligence & Revenue Strategy

Use this workflow when analyzing local market comps, pricing benchmarks, buyer personas, or reverse-engineering sales funnel targets for a property.

## Async Handling Rule

Market research and revenue funnel modeling run asynchronously in the background. Never block indefinitely or trigger duplicate launches.

## Step-by-Step Workflow

### A. Market & Buyer Intelligence
1. Call `get_property(property_id)` first to verify `transaction_type` (`Sale` vs `Rent`), currency, super area, carpet area, and unit configurations.
2. Call `get_latest_market_research(property_id)` to check if a recent completed dossier already exists before launching a fresh run.
3. Call `launch_market_research(property_id, radius_km=2.0, custom_prompt=...)`.
4. Immediately call `wait_for_task(task_id=task_id, section='market', property_id=property_id, max_wait_seconds=30)`.
   - If `completed=true`, synthesize `price_benchmark`, `competitors` (including `carpet_area` and `distance_km`), `demand_patterns`, `buyer_personas`, `buying_signals`, and `positioning_personas`.
   - If `completed=false`, share the current `stage` and invite the user to check again in 30–60 seconds via `get_latest_market_research` or `wait_for_task`.
5. Use `clear_market_research(property_id, confirm=true)` before re-running if the user asks for a clean reset.

### B. Revenue Goal & Reverse-Funnel Strategy
1. Call `launch_revenue_strategy(property_id, prompt=..., target_revenue=..., target_units=..., timeline_days=...)`.
2. Poll the returned `launch_id` with `wait_for_task(task_id=launch_id, section='revenue', property_id=property_id, max_wait_seconds=30)`.
3. Retrieve completed or historical models anytime with `get_latest_revenue_strategy(property_id)` and `list_revenue_strategy_history`.
4. Present the reverse funnel cleanly: Raw Inquiries Required -> Qualified Buyers -> Site Visits -> Units to Close -> Channel Split (Brokers, Direct Digital, Referrals) -> Month-by-Month Milestones.
