# Piccolo Me mockups: shared build kit

Development notes for the three home-page mockups. Not shipped content.

## Files
- One self-contained page per mockup: `mockups/<slug>/index.html` (inline CSS + JS).
- Imagery: `../../assets/web/<name>.webp` (transparent, trimmed to content). Dimensions in `assets/web/manifest.json`. All generated with Higgsfield GPT Image 2.5; prompts in `assets/cutouts/<name>.prompt.txt`.
- Preview: `http://localhost:5317/mockups/<slug>/` (python http.server from the project root).

## Real photography (Piccolo Me's own, `assets/photos/web/`, sizes in its manifest.json)
Sourced 2026-11-26 from piccolome.com.au and the public @piccolome Instagram grid; origin recorded per file. Do not name people in photos (identities are unconfirmed); caption by place or moment instead.
- Stores and people:
  - site-dsc02875 (1536x1024): drive-thru store, yellow umbrellas, white chairs, blue sky.
  - site-dsc03732 (1536x1024): store forecourt, umbrellas, customers.
  - site-dsc2885 (1536x1022): bright store interior, counter, drinks fridges.
  - site-dsc5620 (1536x1022): yellow kiosk store exterior with A-frames.
  - site-bg7 (1035x608): patio with yellow pillars and bistro chairs.
  - site-img27 (816x1000): round store sign on a timber facade.
  - site-bg3 (1351x686): barista in a Piccolo Me tee at the machine.
  - site-img1 (854x1000): smiling barista behind the machine.
  - site-img15 (564x689): two of the team laughing, fries flying (shown beside the founders story on their About page; don't caption names).
  - site-img2 (821x1000): woman holding a berry smoothie.
  - site-purpose (600x863): customer drinking coffee at a table of food.
- Food and drink, lifestyle (Instagram via their site):
  - igmirror-1: iced matcha and a snack in hand.
  - igmirror-2: plated eggs with a Piccolo Me cup, from above.
  - igmirror-3: iced matcha against blue sky.
  - igmirror-4: hands holding yellow takeaway cups and an espresso.
  - igmirror-5: green soft serve in front of the branded mural.
  - igmirror-6: flatbread wrap with an iced coffee.
  - igmirror-7: sandwiches in a box with cups on gravel.
  - igmirror-8: yellow Piccolo Me mug, iced chocolate.
  - site-store-dsc01914: plated dish from above on a dark plate.
- Instagram posts (recent, link each to its post):
  - ig-2026-11-03: Mixolos poster. https://www.instagram.com/piccolome/p/DfSsaYqDnQ8/
  - ig-2026-11-19: "Family owned" Red Bull cans on a yellow towel. https://www.instagram.com/piccolome/p/Df7_1mOF8DC/
  - ig-2026-11-22: two friends with drinks on a car roof. https://www.instagram.com/piccolome/p/DgDuLb3l0os/
  - ig-2026-11-24-reel: couple on the beach with Mixolos. https://www.instagram.com/piccolome/reel/DgI33whkoxz/
  - ig-2026-11-25: friends with drinks by a car, beach. https://www.instagram.com/piccolome/p/DgLcmk4F-bH/
  - ig-2026-11-10: Kemps Creek "We're hiring" post. https://www.instagram.com/piccolome/p/Dflq8CkEi7I/ (careers only)
  - ig-lb-2026-11-21: Piccolo Me Lebanon store crowd. https://www.instagram.com/piccolome.lb/p/Df_3bE4CH5e/
- Catering: banner-catering (1800 wide) is a clean flat-lay photo of platters with no text. Use it as the catering photo.
- Awards: award-editors-choice and award-qsr-2023 are the real QSR Media badges (2024 Editor's Choice, 2023 Best Delivery Initiative).
- Do NOT use: ig-2026-10-05 and ig-2026-11-22-reel (dated promo prices that would read as current offers); banner-meal, banner-mixolos, banner-supertee (text baked into the image).

## Libraries (CDN)
- GSAP 3.13 + ScrollTrigger: `https://cdn.jsdelivr.net/npm/gsap@3.13.0/dist/gsap.min.js`, `https://cdn.jsdelivr.net/npm/gsap@3.13.0/dist/ScrollTrigger.min.js`
- Lenis smooth scroll: `https://unpkg.com/lenis@1.3.4/dist/lenis.min.js` (sync with ScrollTrigger: `lenis.on('scroll', ScrollTrigger.update); gsap.ticker.add(t => lenis.raf(t*1000)); gsap.ticker.lagSmoothing(0)`). Skip Lenis under prefers-reduced-motion.
- Google Fonts allowed.

## Logo
Set the wordmark as type (the site's PNG is 350x100 on a grey box): "piccolo" stacked over "me", lowercase, heavy geometric sans, tight tracking, with "crafted for / the everyday" set small beside "me". Swap for real brand files later.

## Links
- Start your order: https://piccolome.bitebusiness.com/
- App Store: https://apps.apple.com/au/app/piccolo-me/id1556176620
- Google Play: https://play.google.com/store/apps/details?id=com.piccolome
- Catering: https://catering.piccolome.com.au/
- Franchise: https://piccolome.com.au/franchise/become-a-franchisee/
- Careers: https://au.indeed.com/cmp/Piccolo-Me-6/jobs
- Locations: https://piccolome.com.au/locations/
- Instagram https://www.instagram.com/piccolome/ · TikTok https://www.tiktok.com/@piccolome · Facebook https://www.facebook.com/piccolomeau · LinkedIn https://au.linkedin.com/company/piccolome
- Lebanon site: https://piccolome.com.au/lb

## Real content (prices as captured Nov 2026, Church St Parramatta)
Mixolos (Piccolo Me x Red Bull), $9.50 each. Always show: "Contains caffeine. Not recommended for children."
- Blue Dream: Sudachi Lime Red Bull infused with calamansi and blue curacao. Parts: can-lime, calamansi-half, calamansi-whole, splash-blue, ice-cube-a, ice-cube-b, orange-wheel. Hero: mixolo-blue-dream.
- Cherry Kiss: Cherry Red Bull infused with calamansi. Parts: can-cherry, cherries, splash-cherry, calamansi-half, ice-cube-a, orange-wheel. Hero: mixolo-cherry-kiss.
- Citrus Blast: Original Red Bull infused with calamansi. Parts: calamansi-half, calamansi-whole, orange-wheel, ice-cube-a, ice-cube-b (no plain can asset: label the can as text or omit it). Hero: mixolo-citrus-blast.
- Empty cup for the decomposed state: cup-empty.
- Other Mixolos on the menu: Mango Buzz, Lychee Burst, Strawberry Blitz, Tropical Breeze, Watermelon Blast, Zesty Bull.

Kitchen (plate carousel, top-down plates):
- plate-smashed-avo: Smashed Avo & Feta. Smashed avo & feta on sourdough toast with lemon & micro herbs. $12.00
- plate-papa-piccolo: Papa Piccolo. Chicken, cheese, lettuce, avocado, tomato & pesto mayo. $14.90
- plate-bacon-egg-roll: Bacon & Egg Roll. On a soft roll with your choice of sauce. $9.50
- plate-fiorella: The Fiorella. BBQ pulled chicken, Swiss cheese, spinach, tomato & smashed avocado. 1772 kJ. $14.90
- plate-almond-croissant: Almond Croissant. $7.00
- plate-manoush: Manoush. Lebanese zaatar bread with oregano, thyme, sumac, salt and olive oil. $5.50
- Keep the hero's burger (plate-burger-fries, the Piccolo'd Meal) and coffee (flat-white, espresso-shot) out of the kitchen: the user asked for no repeats (2026-11-27).

Safari/iOS: never put CSS filters (blur, drop-shadow) on large or moving cutouts there; on Apple GPUs they can render as blank white tiles. Pages add `.wk` on WebKit and switch filters off.

Papa Piccolo build layers (side view, top to bottom): layer-bread-top, layer-chicken, layer-cheese, layer-lettuce, layer-avocado, layer-tomato, layer-pesto-mayo, layer-bread-bottom.

Coffee:
- Piccologato: espresso served with a chocolate Bambino cone. $8.90. Parts: espresso-shot, gelato-cone, coffee-beans.
- The Sparky: triple ristretto & 3/4 flat white. "When your day needs a jump start." $5.50
- Piccolo Latte $4.20 ("Are you really not going to try a Piccolo!"), Dirty Chai $5.20, Piccotella Bomb $5.50, Sticky Chai $5.20, Guylian Mocha $7.00.

More from the machine (prices captured Nov 2026): Piccolo Latte $4.20, Matcha $4.90, Dirty Chai $5.20, Sticky Chai $5.20, Piccotella Bomb $5.50, Guylian Mocha $7.00.

Email list (real, from piccolome.com.au): "Subscribe to our email list. Stay in the know and receive special offers!"

App: "Get Piccolo'd & skip the queue." Download the app; your first coffee is on us. T&Cs apply.

Stores (address, Friday hours as captured):
- Eastern Creek: 10 Battalion Close, Eastern Creek NSW 2766. 5:30am-2:15pm
- Silverwater: 13/1 Millennium Court, Silverwater NSW 2128. 5am-2:30pm
- Church St, Parramatta: 460 Church St, Parramatta NSW 2150. 7am-3pm
- Elizabeth St, Sydney CBD: 80 Elizabeth St, Sydney NSW 2000. 7am-2:15pm
- Royal Botanic Gardens: opposite 143 Macquarie St, Sydney NSW 2000. 6:30am-2:30pm
- WSU Westmead: 160 Hawkesbury Rd, Westmead NSW 2145. 6:30am-4:30pm
- Ryde Hospital: Denistone Rd, Denistone NSW 2114. 6:45am-2pm
- Penrith: 121 Henry St, Penrith NSW 2750. 6:30am-2pm
- Lonsdale St, Melbourne: 456 Lonsdale St, Melbourne VIC 3000. 7am-2:30pm
- Anketell St, Canberra: 229/150 Anketell St, Greenway ACT. 6:30am-2:30pm
- Innovation Campus, Wollongong: 68 Squires Way, North Wollongong NSW 2500
Regions: NSW, VIC, ACT, SA and Lebanon. Do not state a store count.

Story: family owned since 2012. Founders Charlie and Roy grew up in hospitality; Charlie started as a barista and won Sydney's favourite café award; Roy was a barista while studying marketing. "It's the only thing they know how to do."
Awards: QSR Media Awards 2017 Rising Star, 2023 Delivery Initiative, 2024 Editor's Choice.
Voice lines in use: "Get Piccolo'd", "Time to get Piccolo'd!", "The best part of the AM is PM", "Built on family, powered by caffeine", "Crafted for the everyday", "Join our caffeinated family".

Published kJ (piccolome.bitebusiness.com menu, Church St Parramatta, captured Nov 2026): Smashed Avo & Feta 2390 kJ; Bacon & Egg Roll 2014 kJ; Papa Piccolo 2680 kJ; The Sparky 528 kJ; Flat White 580 kJ; Latte 580 kJ; Piccolo Latte 264 kJ; Cappuccino 589 kJ; Mocha 775 kJ; Dirty Chai 639 kJ; Sticky Chai 874 kJ; Matcha 629 kJ; Chai Latte 619 kJ; Hot Chocolate 708 kJ; Macchiato 53 kJ; Long Black 4 kJ; Cheese Me 1216 kJ; Piccolo Reuben 2238 kJ; The Frenchy 2257 kJ; The Gloria 1693 kJ; The Jackson 2695 kJ; The Fiorella 1772 kJ. Mixolos, croissants and the Piccologato have no published kJ.
Editor's Choice wording (About page): "recognises some of the best and unique chains in Australia".

Never invent: discounts, testimonials, ratings, store counts, franchise numbers, nutrition beyond published kJ.

## Required sections (each in the mockup's own world, never a generic card grid)
1. First viewport per the direction contract, primary action "Start your order" working.
2. Mixolo decomposition: the full drink cross-fades to cup-empty while the ingredients burst out to labelled, numbered homes; reassembles reversibly. Switch between the three Mixolos.
3. Plate carousel: on Next the current plate spins (about -120deg) while sinking and blurring away; the next plate rises from below spinning into rest. Prev reverses. Buttons + arrow keys + swipe; name, price and description change in sync; aria-live.
4. Papa Piccolo exploded build (layers separate and stack).
5. Coffee: Piccologato decomposition and The Sparky.
6. App offer with store badges as styled links.
7. Find a store: working filter over the store list above, link to the full locator.
8. Family since 2012 + the three QSR awards.
9. Catering, franchise, careers routes. 10. Footer with socials and Lebanon link.

## Motion and craft
- GSAP; arrivals on expo.out / power4.out; exits faster than entrances. Animate transform, opacity and filter on cutouts only; `will-change` only while animating.
- Interruptible: rapid Next clicks, scroll reversal and resize never break state (kill or queue timelines; ScrollTrigger.refresh on resize).
- `prefers-reduced-motion`: no spatial motion, crossfades only, everything visible.
- Content visible without JS (GSAP sets hidden states at runtime only).
- Cutout shadows: soft, offset, blurred `drop-shadow` filters; never zero-offset halos.
- Bans: no eyebrow/kicker labels above headings, no gradient text, no decorative glass, no identical card grids, no emoji as icons (draw SVG icons in one stroke weight).
- Theme `::selection`, `:focus-visible`, caret, scrollbar from the palette. Body contrast at least 4.5:1.
- 1440x900 desktop and 390x844 mobile both work; no horizontal scroll.
