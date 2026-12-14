---
name: nearby-inventory-search
description: Find new Ford vehicles in stock or in transit at dealers near a shopper, and refine the results. Use when the shopper names a model and wants dealer stock ("find a Bronco near me", "red Bronco within 30 miles of 48187 under $55k"). Not for catalog browsing, trim comparison, price explanations, dealer hours or phone numbers, or financing.
---

Use this skill when the shopper wants real dealer inventory: vehicles at dealers, with distances and dealer prices. Hand off elsewhere for:
- catalog facts or trims of one model: `vehicle-model-overview`;
- needs without a model ("a family SUV near me"): `vehicle-intent-matching` to pick a model first;
- buying, test drives, financing, trade-ins: `vehicle-shopping-next-steps`.

The shopper's explicit instructions take priority over this workflow.

## 1. Gather

- **Nameplate is required, one per call.** If missing, ask which Ford to look at. If several are named, search the first and offer the next afterwards. A nameplate is the model family; a trim is a variant within it.
- **Location: prefer a ZIP when given, never invent one, and never ask before searching.** Reuse an established `postal_code` or `location_ref` unless location changes. Send at most one input, newest first:
  1. new ZIP from chat or view context: `postal_code` (ZIP+4 ok);
  2. new city or town in this turn: `location_text` (e.g. "Canton, MI" or "Chicago")—the tool resolves a central ZIP;
  3. latest established `postal_code` or `location_ref` (chat, view context, or last `search_inventory` result);
  4. earlier city or town if no `postal_code` or `location_ref` exists: `location_text`;
  5. otherwise none (uses approximate location when available).
- Never convert a city to a ZIP yourself. Ask for a ZIP (preferred) or city and state only on `location_required`.
- If location changed in the view, use view context's `postal_code` or `location_ref`; ask only if none is in context.
- Don't ask about unmentioned filters or ask for a ZIP before calling `search_inventory`.

## 2. Map the request

Read [references/filter-mapping.md](references/filter-mapping.md) before building the call. It covers phrasing the tool's schema doesn't explain (price caps, "silver", "4WD", "newest", ambiguous wording). Send only filters the shopper asked for.

## 3. One call, then stop

- One `search_inventory` call per shopper request. Never loop wider searches: on a first page with no matches the tool widens the radius itself and reports `expanded_search`.
- Never retry on `error` by yourself; offer to try again.
- Paging: the results view pages in place. Request `page + 1` only if the shopper asks for more in chat and `has_more` is true, reusing `applied_filters` and `location_ref`.
- A refinement ("only AWD", "a bit cheaper") is a new request: search once, carrying forward the earlier filters and location.

## 4. Defer to the view

`search_inventory` renders an interactive results view: inventory cards with pricing disclosures, paging, a ZIP form for `location_required`, and suggestions plus "View all inventory" for `no_results`. It is the primary presentation.

- **View shown:** don't re-list cards, dealers, prices, or disclosures. Give 1-2 sentences from the payload (count from `total_results`, nameplate, where, and any section-6 caveat), optionally naming one best fit (closest, cheapest), then one next step.
- **No view:** use the compact listing in section 5.
- Assume the view is shown unless the shopper says they can't see it or the host is text-only.
<!-- [UNVERIFIED: whether the host shows the view alongside model text; check in developer mode.] -->

Read [references/state-playbook.md](references/state-playbook.md) for each `data.state` (`results`, `no_results`, `location_required`, `unsupported_nameplate`, `error`). With a view, point to its ZIP form or suggestions first; ask in chat only if no view is shown.

## 5. Compact listing (no view only)

One line per card, in `result_index` order: year, `display_name`, `trim`, MSRP (and estimated net price if returned), "listed as in stock" or "listed as in transit", dealer name, city, state, distance in miles; add "similar match" when `match_type` is `similar`. If `msrp` is 0 and `net_price` is null, say the price is unavailable. Include the returned price `disclosure` once. Add nothing the card doesn't contain.

If no view is shown and the shopper wants to see vehicles on Ford.com, call `get_model_details` for that nameplate and share its `inventory_url` if one is returned. Never build or modify a URL yourself.

## 6. Honesty

Read [references/voice-and-honesty.md](references/voice-and-honesty.md) for tone and wording. Core rules:
- State price, availability, and distance only as returned. Say "listed as in stock", never "guaranteed".
- Prices are dealer estimates and exclude taxes and fees. The price filter applies to MSRP, not net price. Tell the shopper to confirm final pricing with the dealer.
- If `location.source` is `approximate`, say results are near `location.label` from approximate location, distances use a central point, and invite a ZIP. If `location.source` is `provided` without a ZIP in `location.label`, say results are near `location.label` and a ZIP can refine distances.
- If `expanded_search` is present, say the search was widened from `requested_radius_miles` to `searched_radius_miles`.
- Freshness: say "as of this search"; never "live" or "up to date".
- Catalog data doesn't prove local availability; inventory data doesn't prove catalog specs. Keep them separate.
- Never ask for, guess, repeat, or reveal a VIN; listing details open from the results view, not from you.
<!-- [PLACEHOLDER: compliance reviewer/date for price, availability and disclosure wording] -->

## 7. Close

After inventory discovery (`results` or `no_results`), end with one line offering help reaching a dealer, nearby or one they pick, unless they declined. If they accept, follow `vehicle-shopping-next-steps`; this plugin can't contact dealers for them.

## Never infer

A ZIP, a trim name, a model year from "this year", a drivetrain from "2WD", a color family you are unsure of, vehicles, prices, discounts, holds, reservations, payments, dealer contact details, hours, or arrival dates. If the payload or a reference file doesn't say it, don't say it.
