# Asli Fare ✈️

**An independent flight-buying agent for India: it searches many booking sites for a domestic flight, applies the card and UPI offers you name, and shows what you'd really pay at checkout.**

The fare on a search page is rarely what you pay. Convenience fees, card surcharges, infant fees and add-ons only show up at checkout, and card offers have fine print. Asli Fare checks the **final amount at the checkout page** across booking sites and airlines, with offers for the cards you name and UPI codes applied, and tells you exactly where to book and how to pay. It isn't a search engine and isn't paid by any airline, booking site or bank.

## What it does
- **Domestic flights within India, one-way and return.** International and multi-city trips are coming later.
- **No setup:** type your trip, then answer one question: "Which cards do you want me to check offers for?", and UPI
- Matches **card offers** for the cards you name (bank and card name only, e.g. "HDFC Infinia", "ICICI Emeralde"), plus UPI and any-card codes
- Searches **in batches**: Google Flights, the airline's own site, MakeMyTrip and EaseMyTrip first, then asks whether to check four more (Goibibo, Cleartrip, Yatra, ixigo), and so on
- Reads the **real total at checkout** for each payment method: credit, debit and UPI totals often differ. Where a site needs your contact details first, it labels the review-page price and reads the checkout total after you type them
- **Compares like for like:** adds the checked-bag price to no-bag fares before ranking
- Labels every offer **applied at checkout**, **seen on review page** or **not confirmed**; unconfirmed offers never count in the headline price
- Shows a **savings breakdown**: search-page price → better site → offer → fees → what you pay
- Says **whether the price is good**, when Google Flights rates the route's prices as low, typical or high
- Shows a **live results page** that updates after each site, where your Claude app supports artifacts, and a table everywhere
- Prices return trips as one booking *and* as two one-ways
- Knows about infants, seniors, students and armed-forces fares, and nudges for comfortable timings when needed
- Checks **nearby airports** (Delhi's DEL / Hindon / Jewar, Mumbai's BOM / Navi Mumbai, Goa's Dabolim / Mopa)
- **Calls out anything non-standard:** stops, no checked bag, self-transfer, odd hours, another airport
- Flags **app-only offers** it can't apply on the website
- Is **honest about scope:** "Cheapest of 6 sites checked, at 2:35 am", never "cheapest in India"
- Asks you to **check every detail and the final amount** before you pay
- After booking: checks the **amount charged matches the quote**, to the rupee
- Replies in **English or Hindi**

## Safety promises
- **Never pays.** It stops on the checkout page. You pay yourself.
- **Never creates a booking** or says a fare is held.
- **Never types card numbers, CVVs, OTPs, UPI PINs or passwords.**
- Takes cards by **name only**; it won't accept card numbers or photos.
- **Never asks for your email or mobile to compare prices.** Uses **placeholder names** just for comparing prices. **You type the real passenger details yourself** on the site you pick; it fills them in only if you ask.
- Never adds insurance, seats, meals or other add-ons unless you ask.

## What it opens, shares and saves
- **No server and no code of ours.** Asli Fare is a set of instructions for Claude. Nothing runs anywhere else.
- **Opens** flight search, booking and airline sites through Claude's browser tool: Claude in Chrome if connected, otherwise the browser inside the Claude desktop app. Several tabs are opened at once.
- If you're signed in to a site and it fills in your saved contact details, Asli Fare leaves them as they are and doesn't copy them.
- **Types** placeholder passenger names into those sites' forms, only to compare prices. It stops at the passenger form on the site you pick, and **you type the real names, dates of birth, email and mobile yourself**. It types real details only if you ask it to, using what you give in that chat.
- **Stops at the checkout page.** You pay on the site yourself.
- **Sends nothing** to the plugin's author.
- **Saves nothing.** It doesn't use Claude's memory or past chats and keeps no profile. It gives you one line with the cards you named, to paste next time.
- Full privacy policy: [PRIVACY.md](PRIVACY.md).
- The sites' own privacy terms and your Claude app's data settings still apply: your app may keep the chat or its own memory, depending on your settings.

## Requirements
- Claude with a browser tool that can use live websites (e.g. Claude in Chrome, or Claude's built-in browser in the desktop app). Without a browser it gives search-based estimates only, clearly labelled.
- Web search.

## Install
**Claude Code:** add this GitHub repo (rahulrk1991/asli-fare) as a plugin marketplace, then install the asli-fare plugin from it.

**Claude app:** add the skills/asli-fare folder as a skill, where your plan and organisation allow it.

## Try it
- "Delhi to Goa on 20 Jan. I have an HDFC Regalia and an ICICI Amazon Pay card."
- "Bengaluru to Pune next Friday evening. Which site and card give the best final price?"
- "Mumbai to Kolkata this weekend, paying by UPI."

## Good to know
- Prices and offers change by the minute. Every price is labelled **checked at checkout**, **checked on review page** or **estimated**, with the time it was checked.
- Not affiliated with any airline, booking site or bank.

## Licence
MIT
