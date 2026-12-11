# Changelog

All notable changes to Asli Fare. Versions follow MAJOR.MINOR.PATCH; bump `version` in `.claude-plugin/plugin.json` to match.

## 1.0.6 — 2026-12-11
- New listing description: leads with India and the real price, says "up to 12 sites" and "the offers you name". Same text in the plugin and marketplace files.
- Shorter skill description that fits on the skills page; skill and plugin versions match again.
- README: examples first, a five-point summary, an illustrative savings example, one privacy and safety section, and clearer notes on sign-ins, bot checks and the after-booking check. No change to how the plugin works.

## 1.0.5 — 2026-12-11
- Listing description now matches everywhere (the directory page was still showing the old one). No change to how the plugin works; the skill itself is unchanged and still says v1.0.4.

## 1.0.4 — 2026-12-11
- Same as 1.0.3, with the examples in the README and skill written as plain text instead of code blocks. No change to how the plugin works.

## 1.0.3 — 2026-12-11
- New listing description and search keywords, a clearer skill description, and README wording that matches. No change to how the plugin works.
- Icon setup back to how 1.0.0 had it; the listing icon is set in the directory portal.

## 1.0.2 — 2026-12-11
- Listing icon moved to the place the directory reads it from, so the logo shows on the listing. No change to how the plugin works.

## 1.0.1 — 2026-12-11
- First try at the listing icon (a PNG version of the logo). Not released: the directory refused it.

## 1.0.0 — 2026-12-11
- First public release. Same behaviour as 0.2.8, which passed live run 6 (real trip and loading placeholders from the start, parallel checks with in-place updates, "check 4 more", results-in-chat choice, checkout hand-over, return trip).
- Directory compliance: the results page ships as a written description (`references/results-view.md`) that Claude builds the page from, instead of a code template, and plugin files no longer contain web addresses. The page keeps the same sections; its exact look can vary slightly between runs.

## 0.2.8 — 2026-12-11
- Results page: loading placeholders (skeleton rows and tiles) until the first prices arrive, and for sites still being checked.
- Fix: the page could go live showing the template's sample sites ("Site A", "Site B"). The template now has no sample data, the trip and sites are filled in before the first publish, the page is checked before any site is opened, and it warns if sample data ever shows.

## 0.2.7 — 2026-12-11
- Parallel checking is now a fixed procedure (all tabs first, then helpers), announced in the first message so the user's reply covers it.
- First message asks where results go: live page (default) or chat.
- New results view: progress bar, step per site, winner card, price bars, last-updated time, next-batch button.
- Next batch offered as a tappable choice.

## 0.2.6 — 2026-12-11
- Live results page: one artifact, created before the first site and updated after each, with "checking now" rows.
- Claude in Chrome off: says so once and carries on in the built-in browser.
- A stuck site no longer holds up the others.
- Guest checkout: records that EaseMyTrip and IndiGo asked for a mobile number.
- "Find it" means no pauses short of payment and typing details.
- A chat with an older copy loaded is told to start a new one.

## 0.2.5 — 2026-12-11
- No email or mobile asked for price checks. Sites that need them are labelled "checked on review page"; the checkout total is read at hand-over.
- Parallel by default: a batch's sites open in separate tabs at once; helpers are used without asking where available.
- No mid-run questions about which site or coupon to check next. Coupons are tried on each site before it is ranked.
- Browser: preferred or requested one first, then Claude in Chrome, then the built-in browser. Says which it is using.
- Interactive comparison is now required where the chat can show it, from a fixed template.
- Announces its version in the first reply.

## 0.2.4 — 2026-12-11
- Passenger details: the user types real names, dates of birth, email and mobile on the chosen site's passenger form. Asli Fare stops there, then continues to checkout and re-checks the total. It fills them in only if the user asks, using only what they give in that chat. Placeholder names are still used for price checks.
- README "Safety promises" and "What it opens, shares and saves" updated to match.

## 0.2.3 — 2026-12-11
- Wording: "offer cards" dropped as a label. Asks "Which cards do you want me to check offers for?", then says "the cards you named" and "card offers"; never "your cards" or "card brands". The copy-paste line stays "Check offers for: ...".

## 0.2.2 — 2026-12-11
- Scope: domestic flights within India, one-way and return. International and multi-city moved to later.
- Positioning: an independent flight-buying agent that finds the cheapest way to book.
- Wording: "offer cards" / "cards to check offers for", never "your cards".
- Offer labels: applied at checkout, seen on review page, not confirmed. Unconfirmed offers and cashback never count in the headline price.
- Like-for-like ranking: the checked-bag price is added to no-bag fares before ranking.
- Batches of about four sites, most useful first; each batch's best options checked at checkout; asks before checking more.
- Scope line with the time checked; savings breakdown; "is this a good price?" from Google Flights' price-level note when shown.
- Interactive comparison where the Claude app can show visuals; table everywhere.
- Booking guard: never creates a booking or says a fare is held.
- README: "What it opens, shares and saves"; save-nothing wording with the copy-paste line.

## 0.2.1 — 2026-12-11
- No setup or form: type the trip, then one question for cards and UPI, with popular cards as an example. Follow-ups only when the price depends on them.
- Defaults stated up front: 1 adult, 15 kg, no add-ons, non-stop and one-stop.
- Impossible and past dates are rejected; card numbers are never accepted.
- Progress updates while checking: cheapest so far and sites checked.
- Before payment, the user is asked to check all details and the final amount.
- No use of Claude's memory or past chats, no saved profile, no savings running total. A copy-paste card line instead.
- Card catalogue: DBS added; OneCard's several issuing banks listed.

## 0.2.0 — 2026-12-11
- Card picker at setup: choose banks and cards from a list, or type them; typed names are matched to the catalogue.
- Bundled catalogue of Indian credit cards by bank (`references/cards-india.md`); nothing is fetched to build the list at run time.

## 0.1.1 — 2026-12-11
- Renamed from Sasti Udaan to Asli Fare (plugin name `asli-fare`).
- Profile is never saved in Claude's memory; Claude asks the user for a Drive or local file to keep `asli-fare-profile.md` in.
- Added a logo, and `icon` / `displayName` in plugin.json.

## 0.1.0 — 2026-12-11
- First version: India flight finder skill (domestic + international, one-way, round trip, multi-city).
- Card/UPI offer matching by card name only; checkout-page price checks per payment tab.
- Optional setup/profile, placeholder names for price checks, nearby-airport checks.
- Call-outs for stops, no checked bag, self-transfer, odd hours, transit visas; app-only offers flagged.
- After booking: charge check vs quote, savings tally, trip summary for later agents.
- English or Hindi replies.
