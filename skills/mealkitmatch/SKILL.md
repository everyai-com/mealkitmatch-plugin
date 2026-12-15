---
name: mealkitmatch
description: Match meal kits to diets with MealKitMatch's tools (match kits, plan week, quote week, compare kit tiers, suggest swaps, delivery schedule). Use when someone asks for help with any of these.
---

# MealKitMatch

The plugin connects the `mealkitmatch` MCP server. Pick the tool that matches the question:

- **Match kits** (`match_kits`): Match a meal-kit catalog you supply against a diet profile (diets, allergies, budget per serving, servings, meals per week, skill): ranked matches with scores, rejected kits with reasons, and a pick.
- **Plan week** (`plan_week`): Rotate kit meals across 1-14 days in order and flag days where the meal makes fewer servings than needed.
- **Quote week** (`quote_week`): Compute weekly meal-kit cost from price per serving, meals per week, servings per meal and shipping: weekly food, weekly total and a monthly estimate (x4.33).
- **Compare kit tiers** (`compare_kit_tiers`): Rank 2-6 meal-kit plans or tiers by value from your own weekly price and rating numbers (score = 60% rating, 40% price) and pick the best.
- **Suggest swaps** (`suggest_swaps`): Flag meals whose ingredient tags clash with avoid tags (e.g.
- **Delivery schedule** (`delivery_schedule`): Compute N meal-kit delivery dates every K weeks, starting with (and including) the first delivery date.

## How to answer
- Lead with the tool's answer, then the figures that matter.
- Prices and times are estimates; say so, and never invent a figure a tool did not return.
- Nothing is booked, sent or paid on anyone's behalf; drafts are for the person to send.
