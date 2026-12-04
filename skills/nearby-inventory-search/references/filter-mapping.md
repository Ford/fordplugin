# Filter mapping

Only phrasing the `search_inventory` schema does not explain. For parameter definitions, rely on the tool's own schema. Send only what the shopper asked for. Extra filters can slow a search, so add color or drivetrain only when requested.

## Location and distance

| Shopper says | Do |
|---|---|
| "near 48187", "my ZIP is 48187", or ZIP entered in the results view | `postal_code` = that ZIP (preferred). |
| ZIP+4 such as "48187-1234" | Pass it as given in `postal_code`. |
| A city or town such as "near Dearborn, MI", "Canton, MI", or "Chicago" | `location_text` = that city or town (with state if given). The tool resolves a central ZIP; never guess a ZIP. |
| A street address with a city and state | `location_text` = its city and state (or `postal_code` if a ZIP is included). |
| A bare state ("in Ohio") or an area code with no city or ZIP | Ask for their ZIP (preferred) or city and state. |
| A non-U.S. postal code | Say the search covers U.S. dealers only. |
| "within 30 miles" | `radius_miles` = 30. |
| "nearby", "close to me", no distance | Omit `radius_miles`. |
| "anywhere", "as far as it takes" | `radius_miles` = 500 and say "up to 500 miles". |
| New ZIP or new city in chat or the results view | Use the new `postal_code` or `location_text`, not the old `location_ref`. |
| Follow-up in the same area | Reuse the established `postal_code` or `location_ref`; never ask for the ZIP again. |

## Price

The price filter applies to MSRP, not net price. Say so once in the summary when you filter.

| Shopper says | Do |
|---|---|
| "under $55k", "up to 55,000" | `max_price` = 55000. |
| "over $40k", "at least 40,000" | `min_price` = 40000. |
| "$40k to $50k" | `min_price` = 40000, `max_price` = 50000. |
| "around $50k", "about 50" | Ask for a range, or omit the filter and say you did not filter by price. |
| "out the door", monthly payment, "with my discount" | Not filterable. Say the filter is on MSRP; payments and discount questions are outside this search. |

## Vehicle

| Shopper says | Do |
|---|---|
| "silver" | `color_families` = ["gray"]. |
| "red or blue" | `color_families` = ["red", "blue"]. |
| A named paint, "dark", "light" | Map only if the family is unmistakable. Otherwise omit and say you did not filter by color. |
| "AWD", "all-wheel drive" | `drivetrain` = awd. |
| "4x4", "4WD", "four-wheel drive" | `drivetrain` = 4x4. |
| "FWD" / "RWD" / "4x2" | fwd / rwd / 4x2. |
| "2WD", "two-wheel drive" | Ambiguous. Omit and say you did not filter by drivetrain, or ask. |
| A trim name | `trim` = the shopper's wording, or a trim string a previous result returned. Never complete or correct a trim from memory. |
| "2025 Bronco" | `year` = 2025. |
| "this year's", "latest", "newest" | Do not guess a model year. Use `sort` = newest, or ask which year. |
| "cheapest", "lowest price" | `sort` = price_asc. |
| "most expensive", "top of the line" | `sort` = price_desc. |
| "closest" | Default sort; omit. |
| "used", "pre-owned", "certified" | Not covered; the search is new vehicles only. |

## [ILLUSTRATIVE] Worked example

"red Bronco within 30 mi of 48187 under $55k" becomes one call:
`nameplate` "Bronco", `color_families` ["red"], `postal_code` "48187", `radius_miles` 30, `max_price` 55000.
