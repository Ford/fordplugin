# State playbook

Branch on `structuredContent.data.state`. All sample lines are [ILLUSTRATIVE]; fill every value from the payload. Unless the shopper declined, results and no_results end with one line offering help reaching a dealer, e.g. "Would you like help reaching a dealer, nearby or one you pick?" If they accept, follow `vehicle-shopping-next-steps`.

"View" means the results view rendered. "No view" means it did not (see SKILL.md, section 4).

## results

Fields to use: `total_results`, `applied_filters`, `location`, `expanded_search`, `has_more`, `truncated`, `cards[].match_type`.

- **View.** 1-2 sentences, no re-listing. "I found 14 red Broncos near the ZIP you gave. Browse them in the results view." Then the close.
- **No view.** One lead sentence, then the compact listing from SKILL.md section 5, then the close.
- Add only what applies: some `match_type` "similar" (say some are close matches rather than exact); `expanded_search` (say the radius was widened); `location.source` "approximate" (see Honesty rules); `truncated` (more exist than can be paged, narrowing filters will show them).
- `has_more`: with a view, say more are in the view. With no view, offer the next page and fetch it only if asked.
- A page with `cards` empty: say this page has nothing to show and earlier pages hold the matches. Do not guess.

## no_results

Fields: `applied_filters`, `expanded_search`, `suggestions`, `location`.

- Be specific: name the nameplate and the filters that were applied, and the widened radius if `expanded_search` is present. Not "nothing found".
- **View.** The view shows the suggestions and a "View all inventory" action; point there first. "No red Bronco under $55,000 MSRP turned up within 500 miles, even after widening the search. The suggestions and 'View all inventory' in the results view may help."
- **No view.** Share the strings in `suggestions` as given.
- Next step: offer one change drawn from the shopper's own filters (price, color, trim, drivetrain) as a new search only if they agree. Do not say the change will find vehicles. Then the dealer-connection offer.

## location_required

- **View.** The view has a ZIP form. Ask for a ZIP (preferred, via the form or chat) or a city and state. Do not search again until they reply (or a ZIP appears in the results view's model context on a later turn).
- **No view.** Ask for their 5-digit ZIP (preferred) or city and state in chat. Never guess one.
- When a ZIP arrives in chat or via the results view's model context, treat it as the shopper's `postal_code` for the session and search once with the same filters; do not ask for their ZIP again on follow-ups.
- A city or town reply, with or without its state, goes in `location_text`; never turn it into a ZIP yourself.
- Follow `reason`: if the city name exists in several states, ask for their ZIP (preferred) or which state they mean; if `reason` lists ZIP codes, relay them and let the shopper choose or enter another.

## unsupported_nameplate

Fields: `message`, `supported_nameplates`.

- Say plainly that this nameplate is not available to search here. Do not apologize at length or guess why.
- Offer the names in `supported_nameplates` as the tool returned them, with no additions. If the shopper's word is one of them under another spelling, offer that one and let them confirm.
- Next step: ask which they would like. No dealer offer yet; no inventory was discovered.

## error

Field: `message` (`source_unavailable`).

- "I couldn't pull up inventory just now, so I can't say what's available." Do not diagnose or name any system, and do not state anything about stock.
- No automatic retry. Offer to try again, and offer the dealer connection as another way forward.
