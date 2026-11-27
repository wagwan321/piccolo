---
name: Piccolo Me
description: Serious coffee and craveable food, set out like a premium catalogue with the café's life running through it.
colors:
  yellow: "#FFC845"
  yellow-hover: "#ffd775"
  paper: "#FFFFFF"
  ink: "#111111"
  ink-hover: "#2c2a26"
  ink-muted: "#57534b"
  rule: "rgba(17,17,17,.14)"
  photo-well: "#ece9e2"
  on-ink: "#FFFFFF"
  on-ink-muted: "#cfc8ba"
  rule-on-ink: "rgba(255,255,255,.18)"
typography:
  display-xl:
    fontFamily: "Big Shoulders Display, Archivo Narrow, sans-serif"
    fontSize: "min(11vw, 158px)"
    fontWeight: 900
    lineHeight: 0.82
    letterSpacing: "0em"
  display-l:
    fontFamily: "Big Shoulders Display, Archivo Narrow, sans-serif"
    fontSize: "clamp(44px, 5vw, 84px)"
    fontWeight: 800
    lineHeight: 0.9
    letterSpacing: "0.005em"
  display-m:
    fontFamily: "Big Shoulders Display, Archivo Narrow, sans-serif"
    fontSize: "clamp(22px, 2vw, 30px)"
    fontWeight: 800
    lineHeight: 1
    letterSpacing: "0.01em"
  price:
    fontFamily: "Big Shoulders Display, Archivo Narrow, sans-serif"
    fontSize: "clamp(28px, 2.4vw, 36px)"
    fontWeight: 800
    lineHeight: 1
    fontFeature: "tnum, lnum"
  body:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "clamp(17px, 1.25vw, 18px)"
    fontWeight: 400
    lineHeight: 1.5
  title:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: "0.01em"
  label:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: "0.05em"
    fontFeature: "tnum"
  fine:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 500
    lineHeight: 1.45
rounded:
  sm: "4px"
spacing:
  margin: "clamp(20px, 5.56vw, 80px)"
  gutter: "clamp(14px, 1.67vw, 24px)"
  section: "clamp(72px, 8.9vw, 128px)"
  folio-gap: "clamp(48px, 6vw, 88px)"
  photo-gap: "12px"
  masthead: "72px"
  container: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.yellow}"
    typography: "{typography.title}"
    rounded: "{rounded.sm}"
    padding: "0 22px"
    height: "52px"
  button-primary-hover:
    backgroundColor: "{colors.ink-hover}"
  button-primary-sm:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.yellow}"
    rounded: "{rounded.sm}"
    padding: "0 14px"
    height: "40px"
  button-on-ink:
    backgroundColor: "{colors.yellow}"
    textColor: "{colors.ink}"
    typography: "{typography.title}"
    rounded: "{rounded.sm}"
    padding: "0 22px"
    height: "52px"
  button-on-ink-hover:
    backgroundColor: "{colors.yellow-hover}"
  link-arrow:
    textColor: "{colors.ink}"
    typography: "{typography.title}"
  control-square:
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    size: "52px"
  control-square-hover:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.yellow}"
  input-search:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "0 14px"
    height: "52px"
  input-on-ink:
    textColor: "{colors.on-ink}"
    rounded: "{rounded.sm}"
    padding: "0 14px"
    height: "52px"
  tab:
    textColor: "{colors.ink-muted}"
    typography: "{typography.title}"
    padding: "8px 0"
  tab-active:
    textColor: "{colors.ink}"
  photo:
    backgroundColor: "{colors.photo-well}"
    rounded: "{rounded.sm}"
  ticker:
    backgroundColor: "{colors.yellow}"
    textColor: "{colors.ink}"
    typography: "{typography.display-m}"
    padding: "14px 0"
  hero-dot:
    textColor: "{colors.ink-muted}"
    typography: "{typography.label}"
    padding: "4px 0"
  hero-dot-active:
    textColor: "{colors.ink}"
  control-play:
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    size: "36px"
  control-play-hover:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.yellow}"
  panel-ink:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-ink}"
    rounded: "{rounded.sm}"
    padding: "clamp(32px, 5vw, 72px)"
  panel-over-photo:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "clamp(24px, 3vw, 40px)"
    width: "min(480px, 100%)"
---

# Design System: Piccolo Me

## Overview

**Creative North Star: "The Living Catalogue"**

Piccolo Me's seasonal catalogue, with the café's life running through it. Art-directed product spreads (cut-out drinks and plates on white paper or ink, prices set as type, hairline rules and numbered folios) alternate with real photographs of the stores, the team, the food and the Instagram feed. The catalogue supplies the order and the structure. The photography supplies the colour, the people and the warmth.

Grounds are white paper and ink. Piccolo Me yellow is the brand accent, used on about a tenth of the surface: the primary button label, the yellow button on ink, the masthead rule, price marks, active and progress states, ink-spread prices and years, and one moving ticker band. Nothing else is tinted. Life comes from photography and motion: an animated hero showcase that turns through three scenes with ingredients floating around the products, a two-row photo reel that drifts and speeds up with scrolling, and a pinned kitchen spread where scrolling slides each plate up and away and brings the next one up from below. Other product spreads (the Mixolos, the Piccologato) are deliberately still, so the moving ones stand out.

The world refuses the banner-and-cards café site, the flat photo-less product page, and discount-flyer devices (starbursts, handwriting, stamps, coupons, halftone). The user also rejected a drenched yellow treatment of this catalogue as "too yellow".

**Key Characteristics:**
- White paper and ink grounds; yellow as an accent of about 10%, never a spread ground.
- Two image families with separate jobs: AI-generated product cutouts for objects that get taken apart or animated, and Piccolo Me's own photographs for places, people and moments.
- One condensed display face in three disciplined sizes, all uppercase.
- Prices as type: display figures with superscript cents, tabular and lining, with a yellow mark under featured prices.
- Hairline rules and numbered folios carry the catalogue structure.
- One solid button and one underlined arrow link.
- The official Piccolo Me logo, never a typeset stand-in.
- Motion signatures (hero showcase, scroll-driven kitchen, photo reel), expo or quart ease-out, no bounce; the other product spreads stay still.

## Colors

Neutral grounds with a single brand yellow; the photography supplies every other hue.

### Primary
- **Logo Yellow** (yellow): the identity colour from the logo disc. It is the label on ink buttons and the fill of buttons on ink, the 3px masthead rule, the bar under featured prices on paper, prices, award years and the Piccologato's "Dip it, or don't." line on ink spreads, the selected tab underline, the kitchen progress bar, social-icon hover fills, the footer logo, and the ticker band. It is never a section ground. The ticker is the one full-width yellow band.
- **Yellow Hover** (yellow-hover): hover fill for yellow buttons only.

### Neutral
- **Catalogue Paper** (paper): the default ground for the masthead, hero, spreads, drawer, search field, the panel that floats over the catering photo, and the hover tags on Instagram tiles.
- **Catalogue Ink** (ink): all type on paper, the primary button fill, the ground of ink spreads (kitchen, coffee, family), the app panel and the footer, and focus rings on paper.
- **Ink Hover** (ink-hover): hover fill for ink buttons only.
- **Warm Grey** (ink-muted): secondary text on paper (leads, descriptions, item codes, folios, fine print, addresses, inactive tabs).
- **Hairline** (rule): every rule on paper, and the track of the hero progress segments.
- **Photo Well** (photo-well): the placeholder behind every photograph while it loads.
- **On Ink** (on-ink) and **Oat** (on-ink-muted): primary and secondary text on ink.
- **Ink Hairline** (rule-on-ink): rules, field borders and the progress track on ink.

### Named Rules
**The Accent Tenth Rule.** Yellow covers about a tenth of any viewport. It marks actions, prices, state and the brand rule, and is never used as a spread or panel ground. The ticker band is the only full-width yellow surface.

**The Photography Carries the Colour Rule.** The UI adds no hues other than yellow. Every other colour on the page comes from photographs and cutouts.

## Typography

**Display Font:** Big Shoulders Display, static Bold / ExtraBold / Black instances, self-hosted from mockups/b-catalogue/fonts/ under the alias `BSD` (with Archivo Narrow, sans-serif). Static instances are used on purpose because the variable font shows seams where strokes overlap.
**Body Font:** Archivo 400 to 800 (with system-ui, sans-serif).

**Character:** A tall, condensed, poster-weight face for names, headlines and prices, paired with a sturdy grotesque that reads cleanly at 17 to 18px.

### Hierarchy
- **Display XL** (display-xl): the hero scene headline ("New Mixolos", "Piccolo'd Meal", "Serious coffee"), uppercase, masked line rise, fitted to the width and to short windows. One is visible at a time; the page's h1 is visually hidden.
- **Display L** (display-l): spread headlines, the kitchen dish name, route names and one-line signoffs on ink ("Dip it, or don't." in yellow), uppercase, balanced wrap.
- **Display M** (display-m): product names on leaders, bylines, sub-heads, list heads, mottos and the ticker phrases. The Instagram handle "@piccolome" is the one element set in lowercase.
- **Price** (price): every price. The dollar sign and cents are 0.52em and top-aligned, with tabular lining figures. The size steps with context: 34 to 44px in the hero, 28 to 36px in price rows, 24 to 26px at Bold in lists and the kitchen index.
- **Body** (body): reading text. Leads are capped at 62ch (36ch in the hero, 34ch for the Mixolo line, 40ch in the kitchen, 58ch in the family story).
- **Title** (title): buttons, links, tabs, navigation (600) and list item names.
- **Label** (label): uppercase, tracked, tabular. Used for item codes and meta ("CF-03 · 528 kJ"), folios, counters, layer numbers, hero scene dots, footer column heads and photo-tile tags.
- **Fine** (fine): price-as-at notes, caffeine disclaimers, photo captions, legal and status text.

### Named Rules
**The Three Sizes Rule.** Display type has three sizes (XL, L, M) plus prices. A new display size replaces one of them; it does not join them. The ledger years (44 to 72px) are the one sanctioned use of Display L-scale figures.

**The Price Is Type Rule.** A price is set in the display face with superscript cents and an accessible label (`aria-label="$9.50"`). Featured prices on paper carry the yellow mark, a bar from 60% to 90% of the line height behind the numerals. On ink, prices are set in yellow with no bar. A price is never a burst, a sticker or part of an image.

**The Real Text Rule.** Menu names, ingredients and prices are always live text, never baked into an image. Photos with text baked in are not used.

## Layout

A 12-column grid inside a container of at most 1280px, with fluid side margins (margin) and gutters (gutter). Product spreads put copy in columns 1 to 5 and the object in 6 to 12. Photo spreads pair copy with a photograph in 5 to 7 columns, or run the photo full-bleed (catering). Every spread opens on the section padding (section) and closes on its folio: a hairline with "Piccolo Me · [spread name]" on the left and the spread number (01 to 12) on the right, set off by folio-gap. Paper spreads and ink spreads alternate down the page.

The masthead is sticky at 72px tall and sits on paper with a 3px yellow rule beneath it. The hero is shorter than the viewport, so the top of the photo reel shows below the fold. The hero puts scene copy in columns 1 to 5 and the scene art in 6 to 12, and closes on a ruled base line carrying the pause control, the three scene dots, the fine print and folio 01.

Photo arrangements are disciplined:
- **Reel:** two full-width rows (150 to 240px tall) separated by photo-gap, each photo at its natural ratio.
- **Wall:** four columns of 4:5 tiles at gutter spacing (two columns on phones).
- **Pair:** two 4:5 frames, the second dropped 40 to 96px.
- **Single frames:** 4:3, 3:2 or the source ratio.
- **Full-bleed:** a band 480 to 700px tall with a floating paper panel.

Breakpoints:
- **1100px:** kitchen index thumbnails lose their text.
- **960px:** the masthead collapses to a small Order button and a menu drawer.
- **760px:** the grid becomes one column, the hero dots stretch to share the row, the Mixolo stage stacks under its list, route rows become a thumbnail plus text, and the photo wall goes to two columns.

Rows of data (prices, stores, awards, coffee lists) are ruled lists: a hairline above each row, a closing hairline under the last, and name and value justified on a shared baseline.

## Elevation & Depth

UI surfaces are flat. Depth comes from the cutouts, which drop soft neutral shadows as if lit on the ground beneath them. The one lifted UI surface is the paper panel floating over the full-bleed catering photograph, and it lifts so it reads as separate from the image.

### Shadow Vocabulary
- **Cutout on paper** (`filter: drop-shadow(0 28px 26px rgba(17,17,17,.2))`, softer at .14 to .16 for ingredients and sandwich layers): product cutouts on white; the hero's floating ingredients use `0 14px 14px rgba(17,17,17,.18)`.
- **Cutout on ink** (`filter: drop-shadow(0 24px 24px rgba(0,0,0,.6))`; the kitchen plates use `0 16px 20px rgba(0,0,0,.5)`): cutouts on ink spreads, which need a deeper shadow to read.
- **Panel over photo** (`box-shadow: 0 18px 40px rgba(17,17,17,.18)`): only the paper panel that floats over a full-bleed photograph.

### Named Rules
**The Lit Object Rule.** Cutouts get `drop-shadow` filters, never boxes. Photographs get no shadow. The only UI shadow is the soft ambient lift on a panel floating over a photo; hard or offset shadows are never used.

## Shapes

Shapes are rectilinear and quiet. One small radius (rounded.sm, 4px) covers every button, field, control, panel and photograph, and focus rings round to 2px. Award badges are the only circles, because they are round artwork. Structure is drawn with 1px hairlines. Active states use thicker rules: a 3px yellow underline on tabs, a 2px ink fill in the hero scene segments, and a 2px yellow kitchen progress bar. The current kitchen-index item is marked by brighter text only. Leaders are 1px ink lines (white on ink) ending in a 2.5px dot. Nothing rests tilted, except the hero's loose ingredients, which drift a few degrees as they float. Products rotate only in motion.

## Components

### Buttons
Solid, confident, one system.
- **Shape:** gently squared (rounded.sm), 52px tall; the small variant is 40px.
- **Primary:** Catalogue Ink fill with a Logo Yellow label, Archivo 700 at 15px, followed by a drawn 18px arrow. On ink spreads, in the app panel and in the footer it inverts to a yellow fill with an ink label.
- **Hover / Focus:** the fill shifts to its hover tone (.25s) and the arrow nudges 3px right. Focus is a 2px outline at a 3px offset, in ink on paper and in yellow on ink.
- **App store buttons:** the yellow-on-ink button carrying a brand glyph and a two-line label.
- **Text link:** the only secondary action. Archivo 700 at 15px, underlined at 1.5px with a .32em offset, followed by a 16px drawn arrow that nudges on hover. Route rows act as the link's hit area, and their thumbnail scales to 1.05 on hover.
- **Control:** a 52px square with a 1px outline in the current text colour, used for previous and next. It fills with ink on paper, or with yellow on ink.

### Inputs / Fields
- **Style:** 52px tall, 1px ink border on paper (Ink Hairline on ink), rounded.sm, Archivo 500 at 16 to 17px. The search field carries a drawn magnifier.
- **Focus:** 2px outline at a 2 to 3px offset (`:focus-within` on the search label).
- **Status:** results counts and validation messages appear as live-region label or fine text under the field.

### Navigation
- **Masthead:** paper ground with a 3px yellow base rule. The logo sits on the left, then six Archivo 600 links at 15px with 28px gaps, then the primary button on the right. On hover, a 1.5px underline draws in from the left.
- **Mobile:** a small Order button and a 40px outlined menu toggle open a paper drawer with ruled rows in Display M at 26px and a full-width button.
- **Logo:** the official Piccolo Me wordmark SVG with its "crafted for the everyday" line (assets/brand/logo-wordmark*.svg, sourced from Piccolo Me's ordering site, origin sidecars beside each file). It is black (logo-wordmark.svg) on paper in the masthead at 40px tall (32px on phones), and yellow (logo-wordmark-yellow.svg) on ink in the footer at 72px. A white variant exists for other ink uses.

**The Brand Logo Rule.** Only the official logo files are used: never retype, redraw, recolour beyond the supplied black, yellow and white files, stretch, outline or add effects to the wordmark. Black goes on paper; yellow (or white) goes on ink.

### Tabs
Text tabs in Archivo 700 at 15px, Warm Grey at rest. The selected tab turns ink with a 3px yellow underline. Arrow keys move between tabs. Switching drink crossfades the stage, the ingredient list, the name and the description (.45s); nothing else moves. On phones the tabs become an equal three-column row.

### Hero Showcase (signature)
Three scenes (New Mixolos, Piccolo'd Meal, Serious coffee) auto-advance every 10s. Each scene has a Display XL headline, a Display M byline, a lead, a marked price and the shared actions. The art pairs product cutouts on hairline name leaders with loose ingredient cutouts at three depths that bob on slow yoyos. With a fine pointer, the art leans toward the cursor and nearer ingredients move further.

On a scene change, the outgoing products spin to -90deg, sink 60px and blur away, its ingredients shrink out, and the copy rolls up. The incoming products rise from +90deg into rest (1s, power3.out), the ingredients pop back, and the headline lines slide up out of their mask.

The base line carries a 36px outlined pause/play control and three labelled dots, each with a 2px segment that fills in ink over the 10s. The timer pauses on hover, on focus, offscreen, in a hidden tab and when paused by the user. Under reduced motion there is no timer, the pause control is hidden, and the dots crossfade between scenes.

### Mixolo Spread
Still by design. The finished drink stands in the stage beside a ruled list of what goes in it, each ingredient with a one-line note, under a "What's in a Blue Dream?" headline and drink tabs. The foot row carries the name and marked price, the description, an order button and the caffeine line.

### Piccologato Spread
Still by design, on ink. The espresso and the Bambino cone stand side by side over the beans, with a hairline-leadered label, then "Dip it, or don't." in yellow Display L, the price row and the lead. A barista photograph sits beside it.

### Photo Frame
A 4px-radius, overflow-clipped frame on the Photo Well, with the image set to `object-fit: cover`. A frame reveals once, either with a clip-path wipe (upward, or from the right) or a 1.08-to-1 scale settle. Captions sit 10px below in fine type and name the place or the moment, never the person.

### Photo Reel (signature)
Two rows of real photographs drift in opposite directions (70s and 80s loops). Scroll velocity speeds them up to six times, and they ease back afterwards. The reel pauses offscreen. It is headed by the "@piccolome" handle, a one-line lead and a "Follow on Instagram" link.

### Ticker
One yellow band with a 1px ink rule above and below, carrying the brand's real phrases ("Get Piccolo'd", "The best part of the AM is PM") in Display M, drifting on a 38s loop and speeding up with scroll velocity. There is one ticker per page.

### Instagram Wall
A four-column grid of 4:5 tiles, each linking to its real post. On hover the image scales to 1.05 and a paper "View post" label tag rises into view.

### Price Row (signature)
A hairline, then the item code and meta on the left in label type and the price on the right, sharing a baseline. It appears under every featured product.

### Leader Label
A product name in Display M joined to its object by a 1px hairline leader (vertical under the hero products, horizontal for the Piccologato cone and the sandwich layers). Labels are fully hidden or fully opaque, never left half-faded.

### Scroll-driven Kitchen (signature)
A pinned ink spread with a clipped square stage. Each step of scrolling (about 0.9 viewport, 0.6 on phones) slides the current plate up and out of the stage while the next slides up from below, each turning a slight 14deg on the way (power2.inOut). Plates stay fully opaque and unblurred. Each dish holds still for about a third of its step. The name, description and price row roll in sync. Below sits a six-item index, whose current item is shown by brighter text, and a 2px yellow progress rule that reads 0 at the first dish at rest and full at the last. The spread snaps gently to the nearest dish once scrolling settles. The arrow buttons, the index and the keyboard all scroll to a dish.

### Folio
The closing rule of every spread: a hairline, the spread name in label type on the left and its two-digit number on the right.

### Motion
Expo or quart ease-out with no overshoot or bounce. Motion lives in the hero, the kitchen, the photo reel and ticker, the sandwich layers (scroll-scrubbed into a stack) and one-time entrances; the Mixolo and Piccologato spreads are still. Entrances rise 16 to 36px and fade. Photos reveal once, never on every section. Smooth scroll uses Lenis. Under reduced motion nothing pins, auto-advances or drifts: the first reel row becomes a horizontal scroll-snap strip, the second row and the duplicate loop items are hidden, the kitchen becomes a static ruled list of every dish with its plate, and every other moment becomes a crossfade with all content visible.

## Do's and Don'ts

### Do:
- **Do** ground spreads in white paper or ink and alternate them; keep yellow to about a tenth of the surface.
- **Do** use the AI-generated cutouts (assets/web) for products and ingredients shown as objects, each with its prompt sidecar, and disclose them as AI-generated in the footer. The liquid cutouts (stream-blue, stream-cherry, stream-gold, stream-lime, espresso-splash) exist in assets/web but are unused in the current build.
- **Do** use only the official logo files (assets/brand), black on paper and yellow on ink.
- **Do** use Piccolo Me's own photography (assets/photos/web) for stores, team, food and the feed, each with its origin sidecar, and only the photos listed as usable in mockups/BUILD-KIT.md.
- **Do** caption people by place or moment ("Behind the machine"), never by name.
- **Do** set every price as display type with superscript cents and an accessible label.
- **Do** close every spread with a folio, and put rows of data in ruled lists.
- **Do** use only the primary button and the arrow text link for actions; "Start your order" is always one tap away.
- **Do** carry "Contains caffeine. Not recommended for children." wherever a Mixolo is featured.
- **Do** give every scroll-driven or auto-playing moment a reduced-motion version that keeps every dish, scene and photo visible, and give auto-play a visible pause control.

### Don't:
- **Don't** use yellow as a section or panel ground, or flood a spread with it.
- **Don't** name people in photographs; their identities are unconfirmed.
- **Don't** use photos with text baked in (banner-meal, banner-mixolos, banner-supertee) or posts showing dated promo prices (ig-2026-10-05, ig-2026-11-22-reel).
- **Don't** pass an AI cutout off as a photograph of a real store, or use a real photo as a cutout.
- **Don't** retype, redraw, recolour or add effects to the logo.
- **Don't** use flyer devices: starbursts, handwriting, stamps, coupons, halftone, or products resting tilted.
- **Don't** add shadows to photographs or UI, apart from the one panel floating over a photo.
- **Don't** add a second button style, pill shapes or radii beyond 4px.
- **Don't** add a fourth display size, or set display type in mixed case (the @piccolome handle excepted).
- **Don't** put small uppercase kickers above headlines. Label type is for codes, folios, counters, column heads and tags.
