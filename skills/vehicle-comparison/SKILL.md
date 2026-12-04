---
name: vehicle-comparison
description: Compare two to four Ford vehicles, or two model years of one vehicle, side by side. Use when the shopper asks to compare, contrast, or choose between named models ("Bronco vs Bronco Sport", "Explorer or Expedition for a family of six?", "what changed between the 2025 and 2026 F-150?").
---

Use this skill when the shopper names two to four vehicles, or two or more model years of one vehicle, and wants them compared. If the shopper only describes needs, use `vehicle-intent-matching`; for vehicles at dealers, use `nearby-inventory-search`.

The shopper's explicit instructions take priority over this workflow. If they ask to compare more than four vehicles, compare the four they seem most interested in and offer to swap any of them.

## 1. Resolve every vehicle in one catalog call

1. Call `get_all_models` once. Pass every requested name as a JSON array (`"name": ["Bronco", "Bronco Sport"]`), using one whole nameplate per element. Pass `model_year` (a JSON array for several years) only when the shopper gave a year for every vehicle. Otherwise omit it, so the results list every year for each vehicle.
2. Match each requested vehicle to a returned item's exact `name`. Matching is not partial, so "Bronco" does not return Bronco Sport.
3. If a requested vehicle is missing:
   - Retry that one name once with the closest catalog spelling (for example "F-150" for "F150").
   - If it's still missing, say it isn't in the current Ford catalog and compare the rest. Do not substitute a similar vehicle without asking.

## 2. Choose a model year for each vehicle

- A year the shopper gave, if it is listed. If it isn't listed, list that vehicle's available years and ask about that vehicle only. Carry on resolving and fetching the others.
- Otherwise the newest listed year for that vehicle. Say which year you used.
- For a same-model year comparison (e.g., 2025 vs 2026 F-150), use each requested year.

## 3. Fetch details

Call `get_model_details` once per vehicle with its exact returned `name` and numeric `model_year`. Always pass `model_year`: without it, a name with several years is reported as not found.

## 4. Present the comparison, in layers

- Use a table with one column per vehicle, headed "2026 Bronco", "2026 Bronco Sport", and so on.
- **Rows that decide it come first.** Start with rows for the shopper's own criteria. Then add the core rows: starting MSRP, powertrain, horsepower, seating capacity, and towing capacity.
- **Offer the rest instead of adding it.** Offer trims (count and starting-price range) and key `attributes` as a follow-up, unless the shopper asked for a full comparison.
- Write "Not provided" for any missing value. Never treat missing as zero, "no", or equal to the other vehicle.
- Below the table, add one plain-text line noting that prices are starting MSRPs, taken from the returned `disclaimer` (its `title` or first sentence, never its markup). Share full disclaimers only if asked.
- Then give two or three sentences on the differences that matter for the shopper's stated needs. Recommend one vehicle only if the returned data supports it. Otherwise say what would decide it and ask one question.
- For a year-over-year comparison, list only the differences in returned fields. Do not describe redesigns, new features, or recalls the tools did not return.

Offer one next step:
- details on one vehicle (`vehicle-model-overview`);
- dealer stock for one of them (`nearby-inventory-search`);
- Build & Price, using a returned `build_price_url`.

## Never

- Use, mention, or pass an internal `id` or `model_id`.
- Invent specifications, prices, incentives, availability, links, or model years.
- Declare a winner that the returned data does not support.
- Retry a failed call with guessed values. Surface the returned error message plainly.
