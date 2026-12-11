# Asli Fare ✈️

**No more checkout surprises!**

Find what an Indian domestic flight really costs. Asli Fare checks up to 12 booking and airline sites, tries the card and UPI offers you name, adds the checkout fees, and stops before payment so you pay yourself.

The fare on a search page is rarely what you pay. Convenience fees, card surcharges, infant fees and add-ons only show up at checkout, and card offers have fine print. Asli Fare is independent: it isn't paid by any airline, booking site or bank.

## Try it
- "Delhi to Goa on 20 Jan, paying by UPI."
- "Cheapest way to fly Bengaluru to Pune next Friday evening? I have an HDFC Regalia."
- "Mumbai to Kolkata return, 14 to 17 Feb, 2 adults and a baby. Check offers on HDFC Infinia, ICICI Amazon Pay and UPI, and keep to comfortable hours."
- "Delhi to Goa on 20 Jan with a 15 kg bag. Compare the airline's own site with the booking sites, include Hindon and Mopa airports, and tell me which card gives the lowest final price."

## What it does
- **The real price at checkout,** for each way you might pay: credit card, debit card and UPI totals often differ.
- **The card and UPI offers you name,** each labelled applied at checkout, seen on review page, or not confirmed. Unconfirmed offers never count in the headline price.
- **Like-for-like comparison:** adds the bag price to no-bag fares and checks nearby airports.
- **A live results page** that updates as each site is checked, where your Claude app supports it.
- **Never pays and never types card details.** You pay on the site yourself.

## Example result
Illustrative only, not a real search:

| Step | Amount |
|---|---|
| Lowest price on a search page | ₹8,500 |
| Better booking site | −₹400 |
| Card offer (applied at checkout) | −₹750 |
| Checkout fees | +₹250 |
| **You pay** | **₹7,600** |

## Requirements
- Works best in the Claude desktop app or with Claude in Chrome. Without a browser tool it gives search-based estimates only, clearly labelled.
- Web search.

## Install
**Claude app:** add Asli Fare from the plugin directory (Customize, then Plugins) on the web or desktop app.

**Claude Code:** add this GitHub repo (rahulrk1991/asli-fare) as a plugin marketplace, then install the asli-fare plugin from it.

## Privacy and safety
- **Never pays.** It stops on the checkout page. You pay yourself.
- **Never creates a booking** or says a fare is held.
- **Never types card numbers, CVVs, OTPs, UPI PINs or passwords.** Cards are taken by name only; it won't accept card numbers or photos.
- **Uses placeholder names** to compare prices and never asks for your email or mobile for that. At the end it stops at the passenger form and **you type the real details yourself**; it fills them in only if you ask.
- Never adds insurance, seats, meals or other add-ons unless you ask.
- **No server and no code of ours.** Asli Fare is a set of instructions for Claude; nothing runs anywhere else, and nothing is sent to the plugin's author.
- **Keeps no profile.** It doesn't use Claude's memory or past chats. It gives you one line with the cards you named, to paste next time.
- **What stays in your Claude account:** the chat, and the live results page if you choose it (trip, sites, prices and card names; no passenger names or contacts). Your Claude app's own settings decide how long these are kept.
- **What the sites see:** the booking and airline sites see the searches, just as if you had made them yourself, and their own privacy terms apply.
- Full privacy policy: [PRIVACY.md](PRIVACY.md).

## Good to know
- Sites are checked in batches of about four, most useful first; it asks before checking more.
- A site may ask you to sign in or pass a bot check. Asli Fare never gets past these for you: it skips the site and says so, or you can do it yourself in that tab.
- Prices and offers change by the minute. Every price is labelled checked at checkout, checked on review page, or estimated, with the time it was checked.
- Not affiliated with any airline, booking site or bank.

## Full details
- **Domestic flights within India, one-way and return.** International and multi-city trips are coming later.
- **No setup:** type your trip, then answer one question: which cards to check offers for, and whether you pay by UPI.
- Matches **card offers** for the cards you name (bank and card name only), plus UPI and any-card codes.
- **Searches in batches:** Google Flights, the airline's own site, MakeMyTrip and EaseMyTrip first, then four more (Goibibo, Cleartrip, Yatra, ixigo) if you want, and so on up to 12.
- Checks the shortlisted options at checkout. Where a site needs your contact details first, it labels the review-page price and reads the checkout total after you type them.
- Shows a **savings breakdown**: search-page price, better site, offer, fees, what you pay.
- Says **whether the price is good**, when Google Flights rates the route's prices as low, typical or high.
- Prices return trips as one booking and as two one-ways.
- Knows about infant, senior, student and armed-forces fares, and keeps to comfortable timings when asked.
- Checks **nearby airports** (Delhi's DEL, Hindon and Jewar; Mumbai's BOM and Navi Mumbai; Goa's Dabolim and Mopa).
- **Calls out anything non-standard:** stops, no checked bag, self-transfer, odd hours, another airport.
- Flags **app-only offers** it can't apply on the website.
- Is **honest about scope:** "Cheapest of 6 sites checked, at 2:35 am", never "cheapest in India".
- Asks you to **check every detail and the final amount** before you pay.
- After booking, if you share a screenshot or the confirmation details, it checks the amount charged matches the quote, to the rupee.
- Replies in **English or Hindi**.

## Licence
MIT
