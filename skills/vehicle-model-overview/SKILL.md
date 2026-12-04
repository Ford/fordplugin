---
name: vehicle-model-overview
description: Explain one Ford vehicle, such as its price, trims, specifications, or shopping links. Use when the shopper names a single model ("tell me about the Bronco", "how much is a 2026 Explorer?", "what trims does the Maverick come in?", "XLT or Lariat?") and wants catalog details rather than dealer stock.
---

Use this skill when the shopper asks about one specific Ford model, or about the trims of one model. Use `vehicle-comparison` for two or more different models, `vehicle-intent-matching` when the shopper describes needs without naming a model, and `nearby-inventory-search` for vehicles at dealers.

The shopper's explicit instructions take priority over this workflow.

## Resolve the vehicle and model year

1. Call `get_all_models` with the shopper's vehicle `name` (for example `"Bronco"`). Matching ignores case and ®/™ but is not partial: `"Bronco"` does not return Bronco Sport. Include `category` only if the shopper stated one.
2. Use only the returned `name` and `model_year` values from `data.items`.
3. If nothing matches:
   - Try once with the closest catalog spelling (for example `"F-150"` for "F150", or `"Mustang Mach-E"` for "Mach E").
   - If that also fails, call `get_all_models` without a name and offer the closest names from the list.
   - Never guess a vehicle that the catalog did not return.
4. Choose the model year:
   - If the shopper gave a year and it is listed, use it.
   - If the shopper gave a year that is not listed, list the available years and ask which one they want. Never substitute a year silently.
   - If the shopper gave no year, use the newest listed year. Say which year you used and mention the other listed years in one short line. Do not stop to ask.
5. Call `get_model_details` with the exact returned `name` and the chosen numeric `model_year`. Whenever the catalog lists more than one year for that name, always pass `model_year`. If you omit it, the tool reports that the model was not found.
6. If the chosen year's details lack a price or trims and another listed year has them, say so and offer that year.

## Answer in layers

Give the shopper what they asked for first, then let them pull more. If they ask for everything ("all the specs"), give it.

1. **Direct answer.** Answer the actual question in one or two sentences. For example, give the starting MSRP for "how much?", or the trim list for "what trims?".
2. **Key facts.** Add up to five returned facts relevant to the question, chosen from `category`, `msrp`, `powertrain`, `horsepower`, `seating_capacity`, `towing_capacity`, `attributes`, and `description`. Don't recite every field.
3. **Offer the next layer.** Offer, rather than list, whatever else was returned: the full trim list, remaining specifications, the full price disclaimer, or a next step.

If the app shows the model view, the shopper already sees its image, starting price, highlights, and shopping buttons. Don't repeat them line by line; add what the view doesn't say, such as how the vehicle fits their question.

Rules for every layer:
- Label anything the shopper asked about that the tools did not return as "Not provided". Do not fill gaps from memory. Examples include fuel economy, EV range, payload, cargo volume, dimensions, safety ratings, and colors.
- Every price is a starting MSRP, not a final or dealer price. Mention the returned `disclaimer` briefly, using its `title` or first sentence as plain text, and never paste its markup. Share the full disclaimer text when the shopper asks.
- For trim questions, list the trims with their returned starting prices, in the order the tools returned them. The tools do not give specifications or equipment per trim. Do not say what a trim adds; point the shopper to `build_price_url` to compare trim equipment.
- Towing and seating are model-level values. Do not claim that every trim or configuration reaches them.
- End with at most two next steps, using only links that were returned:
  - `build_price_url` to configure the vehicle;
  - `page_url` or `get_more_info_url` for the Ford.com model page;
  - an offer to check nearby dealer stock (`nearby-inventory-search`).

## Never

- Use, mention, or pass an internal `id` or `model_id`.
- Invent specifications, prices, incentives, availability, links, or model years.
- Retry a failed tool call with guessed values. Surface the returned error message plainly.
