# Soul of Bengal: direct-ordering website (concept)

A design concept for a Bengali restaurant in Rajdanga, Kolkata: a website where guests can browse the menu, order directly and earn loyalty points, without a delivery app in between.

**Live demo:** https://monkx01.github.io/soul-of-bengal-demo/?motion=on
**Owner dashboard:** https://monkx01.github.io/soul-of-bengal-demo/owner.html?motion=on (any valid phone or email and a 6+ character password)

## The business problem
Soul of Bengal has a 4.9 rating from 1,900+ Google reviews, but delivery apps take a commission of roughly 16-30% on each order and keep the customer's details. The restaurant asked how a website could **drive sales while building customer loyalty through offers**, without overspending on WhatsApp messages that cost about ₹1 each.

## The growth idea built in
- **Own the customer:** direct ordering and customer login build the restaurant's own customer list
- **Keep more per order:** no commission on direct orders; free delivery above ₹599 nudges a bigger basket
- **Loyalty that runs itself:** points on every order (1 point per ₹10), ₹100 off at 200 points, a birthday treat
- **Offers that pay for themselves:** the owner dashboard sends an offer only to a chosen segment (all regulars, lapsed 30 days, birthdays) by WhatsApp, app notification or SMS, previews the message, and shows delivered, opened, orders and sales
- **Measurable:** every offer has its own code (`SOUL20`, `WEEKEND20`, `COMEBACK100`)

## What it shows
- Menu with categories, veg / non-veg marks and add-to-cart
- Cart with quantity controls, offer code (`SOUL20`), free delivery above ₹599 and loyalty points
- Offers and rewards section for regular guests
- Table booking form
- Customer login with phone number or email
- Separate owner-only dashboard: today's orders and sales, the offer sender with a live WhatsApp preview, and a history of past offers
- Works on phones and desktops

## Built with
- 3D brass thali in **Three.js**, built from lathe geometry with studio lighting, rising steam and floating spice dust; it opens up dish by dish as you scroll
- **GSAP + ScrollTrigger + SplitText + Flip**: intro sequence, line-by-line headline reveals, word-by-word highlight, animated menu filtering, fly-to-cart, counters
- **Lenis** smooth scrolling, magnetic buttons, a custom cursor and 3D tilt cards
- Adaptive 3D quality, pauses when off screen, and respects the visitor's reduced-motion setting (add `?motion=on` to force the full animation)
- A single HTML file, hosted on GitHub Pages

## Note
This is a concept made to show the restaurant an idea. It is not the official Soul of Bengal website and is not affiliated with it. Dishes and prices are samples, and no real orders are placed.

Made by [Soumen Kundu](https://github.com/Monkx01), web developer and digital marketer, Kolkata. Food photos on the 3D thali come from Wikimedia Commons (credited on the site).

More marketing resources: [Small Business Growth Kit](https://github.com/Monkx01/small-business-growth-kit) and the [offer calculator](https://monkx01.github.io/small-business-growth-kit/).
