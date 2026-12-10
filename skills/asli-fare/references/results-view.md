# Results view: what the live page shows

Build the live results page yourself from this description, as one self-contained page. Keep it the same page all through the search: publish it once with the real trip, then update that same page at every change of step.

## Look
- Light theme only, soft pastel colours on a pale grey-blue background, white cards with thin borders and rounded corners. One column, at most about 680 px wide, so it reads well on a phone.
- A clean sans-serif font, bold headings, prices in large bold figures with digits that line up.
- Mint green for "done" and the winner, soft blue for "searching", lilac for "trying offers", peach for "reading final total" and for warnings.
- Gentle pulsing on steps that are in progress, and none at all if the viewer prefers reduced motion.

## Sections, top to bottom
1. **Heading:** the trip in large bold text (e.g. "Delhi → Mumbai"), and under it the date and passengers (e.g. "Fri 19 Dec · 1 adult").
2. **Progress card:**
   - a line like "2 of 4 sites finished · updated 3 min ago", or "Batch finished · 4 sites" at the end;
   - a progress bar that fills as sites move through their steps (queued, searching, trying offers, reading final total, done or skipped);
   - one chip per site, coloured by its step, e.g. "IndiGo · trying offers". A skipped site is struck through and shows the reason, e.g. "Cleartrip · bot check".
3. **Summary tiles** (once at least one price is checked on a review page or at checkout; estimates never count here):
   - "Cheapest so far" (or "Cheapest checked" when the batch is done): the total, with site, payment method and how it was checked;
   - "Below search price": how much less than the search-page price, only when it really is lower;
   - "Flight": airline and flight number, times, stops and checked bag.
4. **Call-outs:** a peach warning line for each thing that makes the cheapest option non-standard (a stop, no checked bag, odd hours, another airport and so on).
5. **Payment method tabs:** "Best" plus one tab per payment method seen (e.g. "UPI", "HDFC Regalia Gold"). Picking a tab re-sorts the list by the total for that method. Show the tabs only when there are two or more methods.
6. **Price list,** cheapest first. Each row shows site and payment method, flight, times and stops, how it was checked, and the final total, with a thin bar under it showing the price against the most expensive option. The winner's row is tinted mint. Tapping a row opens its details: fare, discount, fees, code used ("none" if none), offer label and checked bag, plus any warnings for that option. Show only payment methods whose total was actually seen.
7. **Loading placeholders:** while sites are still being checked, show grey shimmering placeholder rows (and placeholder tiles before the first price). Never show made-up rows or prices.
8. **Next batch button,** only when the batch is finished and sites are left: "Check 4 more (Goibibo, Cleartrip, Yatra, ixigo)". If the page can send a message to the chat, the button sends "Check 4 more: …" itself; otherwise it copies that text and says "Copied. Paste it in the chat to start."

## Rules
- The first published version already shows this trip and this batch's sites as queued. It never shows sample sites, "Site A", "Origin" or "Destination".
- It holds the trip, site names, prices, codes and card names only: no passenger names, contact details or booking numbers.
- It loads nothing from other websites, so it works anywhere. Use system fonts.
- Change only what changed at each update, and set the "updated" time to now. Never mark a step that hasn't happened.
