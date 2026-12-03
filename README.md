# 🌾 KhetiKiraya – Local Farm Equipment Rental

A simple local platform that connects farmers who need machinery (tractors, harvesters, seed drills, water pumps, rotavators, sprayers) with nearby owners who have equipment sitting idle.

**Live demo:** _add your GitHub Pages / Netlify link here_

## The problem
Small and medium farmers need machinery for only a few days a season. Buying is expensive, and finding a trustworthy nearby rental is hard. Meanwhile, other farmers own equipment that sits unused for most of the year.

## What it does
**Two roles** (switch from the top bar): Farmer and Equipment Owner.

| Requirement | How it is covered |
|---|---|
| Equipment listings | Owners add/edit listings: type, photo, condition, price/day, availability dates, service radius, delivery fee, blocked dates; can pause/publish |
| Local discovery | Search by equipment type and village, with distance filter (approx. road km), sort by nearest/cheapest/best rated, verified-only |
| Availability calendar | Free / requested / booked / not-offered days; booked days can't be selected; conflicts are explained |
| Rental request | Dates, intended use, acres, pickup or delivery, message to owner, cost estimate |
| Trust | Owner contact hidden until the request is accepted; "ID verified" and "Inspected" badges; rental counts; ratings; report buttons |
| Request status | Pending → Accepted / Declined → Completed (and Cancelled), with "new update" badges |

**Extras:** nearby alternatives and next-free-date suggestions when equipment is unavailable, side-by-side comparison of up to 3 items, reviews after completed rentals, Hindi + English, data-saver mode (hides photos), large-text mode, text-to-speech ("Listen"), two-tap confirmation for destructive actions.

## Try it (2 minutes)
1. As a **Farmer**: pick a village and equipment type, choose dates, open an item.
2. Tap a booked day or pick conflicting dates to see the conflict message and alternatives.
3. Send a request.
4. Switch to **Owner** → *Requests* → Accept. Overlapping pending requests are auto-declined.
5. Switch back to **Farmer** → *My requests* to see the owner's contact details.
6. Try **हिन्दी** and the **Data saver** toggle.

## Design notes: trust, accessibility, low connectivity
- **Trust:** contact details are only shared after acceptance; verification status is visible on every card; reports are available on listings and reviews.
- **Accessibility:** large tap targets (≥44px), icon tiles + text, status shown with icons and words (not colour alone), keyboard focus styles, large-text mode, read-aloud.
- **Low connectivity:** a single static HTML file with no external libraries, fonts or images; photos are optional and can be hidden with Data saver.
- **Languages:** English and Hindi (more can be added in the `HI` dictionary in `index.html`).

## Run locally
No build step. Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

## Limitations (prototype)
- All data is sample data held in memory; it resets on reload. There are no real accounts, payments or messaging.
- Distances are approximate, calculated from sample village coordinates (no map yet).
- Verification flags and phone numbers are simulated.

## Roadmap
Real accounts with OTP login, a backend database, map-based discovery, SMS/WhatsApp notifications, more regional languages, offline support (PWA), and community verification of owners.

## License
MIT
