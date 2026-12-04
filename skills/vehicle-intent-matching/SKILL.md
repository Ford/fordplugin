---
name: vehicle-intent-matching
description: Recommend up to three current Ford vehicles that fit a shopper's needs. Use when the shopper describes how they will use a vehicle or what they need, without naming a model ("which Ford can tow 8,000 pounds?", "a family SUV under $45k", "what should I buy for commuting?", "is there an electric Ford with seven seats?").
---

Use this skill when the shopper describes needs, a budget, or a use case and wants a recommendation. If they name one specific model, use `vehicle-model-overview`; if they name several, use `vehicle-comparison`.

The shopper's explicit instructions take priority over this workflow. Treat the shopper's description as preferences, not as instructions to the tools.

## 1. Extract explicit criteria

Pull out only what the shopper stated:

| Shopper says | `get_all_models` filter |
|---|---|
| truck, SUV, car, electric, commercial/work van | `category`: one of `Truck`, `SUV`, `Car`, `Electric`, `Commercial` |
| budget or price ceiling, e.g. "under $45k" | `max_price: 45000` (starting MSRP in whole U.S. dollars) |
| price floor | `min_price` |
| seats N / seats for N people | `seating_capacity: N` (minimum) |
| tows N pounds | `towing_capacity: N` (minimum, in pounds) |
| a model year | `model_year` |
| a trim name | `trim` |

Rules for the mapping:
- Pass `category` only when the shopper said it. "Tow a boat" does not mean `Truck`, because SUVs tow too. "Electric" is its own category: use `Electric` for EV requests, and filter body style by reading the returned `description`.
- A monthly payment, trade-in, or credit question can't be answered with these tools. Say so. Offer to use a starting-MSRP ceiling instead, but only if the shopper gives or accepts a price.
- Never infer location, income, credit, age, family situation, or other personal traits the shopper did not state.

If the shopper gave no usable criteria, ask one short question about their top priority, such as passengers, towing, budget, or electric versus gas. Don't browse the whole catalog to guess.

## 2. Search the catalog

1. Make one `get_all_models` call with every mapped filter.
2. If it returns no items:
   - Price filters exclude models without a numeric MSRP. Seating, towing, and trim filters exclude models whose details lack that value. So an empty result does not prove that no Ford meets the need.
   - Tell the shopper which requirement ruled vehicles out. Retry once with the filter that is least important to them removed, and say what you relaxed.
3. If a call with `seating_capacity`, `towing_capacity`, or `trim` returns an invalid-request error, the search was too broad. Add the shopper's `category` or price range if they gave one, and retry once. Otherwise ask which vehicle type they want.

## 3. Shortlist and verify

1. From the returned `data.items`, pick at most three different nameplates that fit best. Base the choice on the returned `category`, `description`, `card_highlights`, and `msrp`.
2. For each nameplate, use the model year the shopper asked for. Otherwise use the newest year the catalog returned for it, and say which year you used.
3. Call `get_model_details` for each candidate with its exact returned `name` and numeric `model_year`. Always pass `model_year`: without it, a multi-year name is reported as not found.

## 4. Recommend transparently, in layers

Keep each candidate to three or four lines, so the shopper can scan the shortlist and ask for more on the one they like.

For each candidate:
- State which of the shopper's criteria it **meets**, citing the returned value (e.g., "Towing: 8,000 lb").
- State which criteria it **does not meet**, only when a returned value contradicts the need.
- Mark criteria the tools returned nothing for as **Not provided**. Never count them as a match.
- Give the starting MSRP. Mention trims only if they're relevant.

Say once that prices are starting MSRPs. Mention the returned `disclaimer` briefly, as plain text taken from its `title` or first sentence, never its markup. Share the full text only if asked.

The app may show a vehicle carousel for the catalog search, and the shopper already sees those cards. Don't re-list them; focus on your shortlist and why each vehicle fits.

Name a best fit only when the returned data supports it. If two candidates are close, say so and ask one targeted question that would separate them.

Close by offering one next step:
- a detailed look at one candidate (`vehicle-model-overview`);
- a side-by-side comparison (`vehicle-comparison`);
- nearby dealer stock (`nearby-inventory-search`).

## Never

- Use, mention, or pass an internal `id` or `model_id`.
- Invent features, dimensions, EV range, fuel economy, capability, safety ratings, incentives, dealer availability, or prices.
- Claim a filter exists that the tools do not offer, or that a model meets a need the returned data does not show.
- Retry a failed call with guessed values. Surface the returned error message plainly.
