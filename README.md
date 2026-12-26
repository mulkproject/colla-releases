# Colla — a template-first collage studio for Android

**Colla** turns your camera roll into designed keepsakes. Pick from **67 handcrafted
templates** — clean grids from 2×2 up to a full 4×4 (16 photos), ready-made seasonal
designs, film strips, editorial storyboards and a fully art-directed celebration
series — drop in your photos, adjust every frame, and export a high-resolution PNG
to share anywhere.

> Works **fully offline**. Your photos, edits and exports never leave your device.

---

## ✨ Features

### Template-first creation
- **Step 1 is always choosing a template.** The "Start a collage" flow opens a
  searchable template library with filters for *Ready-made*, *Seasonal*, *Grids*,
  *Film*, *Editorial*, *Playful*, *Minimal*, *Shapes*, *GIF*, *Business* and *Invitations*.
- **103 unique designs**, each with its own palette, backdrop, decorative doodles,
  typography and slot geometry - including a 16-photo 4x4 grid as the maximum.

### Ready-made designs (50 of them)
Pre-composed boards — photos, borders, colours and text already set — for
Christmas, autumn, Halloween, winter, spring, summer, Valentine's, birthdays,
New Year and more. Just swap the sample photos and words for your own. Ready-made
designs **never export their sample photos**: the app blocks export until every
sample frame has been replaced with one of yours.

### Animated GIF templates (10 of them)
Ten designs built around seamless looping motion - glitter & sparkles, a soft
shimmer sweep, glowing bokeh orbs, tumbling confetti, rising hearts and drifting
snow, fireworks, sakura petals, glossy bubbles and aurora ribbons. They animate
live in the editor and **export as real animated GIF89a loops** (480 px,
24 frames, ~2.5 MB, loops forever) instead of PNG, saved to the
gallery or shared straight to your apps. Everything else still exports PNG.

### Borders for every season
Pick a decorative frame for any template in the Style panel: Christmas (holly,
berries and a red-gold ribbon), Winter, Spring blossoms, Summer, Autumn leaves,
Halloween pumpkins and bats, Valentine hearts, Birthday confetti, New Year
sparkles, or a warm gallery mat. Borders are painted into the export.

### Make every photo fit
- **Pinch to zoom** and **drag to pan** any photo right on the canvas
- **Double-tap** a photo to open the full framing sheet (pan, zoom, fill/fit, reset)
- Tap a photo to replace, adjust or remove it; fill every empty frame in one go

### Text with personality
Title + subtitle with five font families (serif, italic, poster, script, sans),
size slider, colour swatches, nine placement positions and uppercase styling —
rendered into the final image.

### Editable captions & sticker labels
The small texts that sit on a design — handwritten polaroid notes, the chip
labels under photo-corner cards and the sticker chips ("GOOD TIMES", "COZY
DAYS", "THE PROCESS"…) — are all editable in one place (Layout tab →
**Captions**). Per-style character budgets (e.g. 22 for polaroid notes, 14 for
chips) keep every layout balanced; each field shows a live counter and a
one-tap reset back to the design's original words.

### Saved projects
Tap the **bookmark** button in the editor to save the whole collage — layout,
photos, framing, border, captions, sticker labels, text and filter — to the
phone. A **"Your projects"** strip on the home screen lets you reopen any
project and keep editing, or delete it. Everything stays on-device.

### 🗂 Your projects page
A dedicated page for every saved collage, reachable from the **bookmark icon
in the home header**, the "See all" link on the home strip, or the empty-state
CTA — browse, reopen, keep editing, or delete. The home header keeps quick
buttons for both **Your projects** and **Check for updates**.

### Export & share
- High-resolution PNG export (up to 1600 px longest side) saved straight to your
  gallery's Colla album (or downloaded on the web)
- **Quick share** row in the export sheet: one-tap hand-off to WhatsApp,
  Instagram, Facebook or X, plus the classic Android share sheet under "More"
- Seven colour-mood filters, seven background swatches, spacing and corner
  sliders, decorative confetti/stars/blobs/swatch-board layers

### Storyboard series (9 art-directed templates)
Fully designed boards with washi tape, gold photo corners, sticker chips,
ribbon banners, fireworks, colour swatches and torn-paper textures:

| Template | Mood |
| --- | --- |
| Celebrate Today | gold ribbons & champagne doodles |
| Happy Birthday | balloons, cake & gift tags |
| Christmas Moments | washi tape & pine sprigs |
| Plum Midnight / Cheers to 2027 | New Year fireworks |
| Weekend Stories | moodboard with swatch grid |
| Collected Moments | 6-photo storyboard with film strip |
| Holiday Moments | five gold-trimmed frames |
| Before & After | twin transformation cards |

---

## 📲 Install

1. Download the latest APK from [`releases/`](releases/) in this repo, or from a
   GitHub Release if one is published.
2. Open the APK on your Android phone (Android 8+ may ask to allow installs from
   your browser once — a standard Android security step).
3. Install and enjoy. No account, no internet required.

Minimum Android version: **API 21 (Android 5.0)+**.

## 🔄 In-app updates

Colla checks GitHub for a newer version and shows an **Update available** banner
on the home screen. Tap **Update** and the app downloads the new APK with a
progress bar, then opens Android's package installer.

- The first update asks for a one-time *"Install unknown apps from this source"*
  permission — that's Android protecting you, allow it for Colla.
- Checking for updates is the **only** network call the app makes by itself, and
  it never uploads anything.

## 🔒 Privacy & data safety

- Photos are loaded into memory for editing and **never uploaded** anywhere.
- Exports are saved to your gallery on-device, or shared **directly from your
  phone** to the app you pick — Colla adds nothing in between.
- No analytics, no tracking, no accounts.
- `INTERNET` permission is used exclusively for the update check.

## 🛠 Release process (maintainers)

The release repo layout:

```
latest.json                        ← update manifest the app reads
releases/v1.0.0/app-release.apk    ← versioned APK artifacts
```

To ship a new version:

1. Bump `version:` in `pubspec.yaml` of the app repo (e.g. `1.1.0+2`).
2. `flutter build apk --release`
3. Copy the APK to `releases/v<new>/app-release.apk` in this repo.
4. Update `latest.json` with the new `version`, `notes`, `apk` path and `size`.
5. Commit and push — installed apps pick the update up on their next launch.

Alternatively, publish a GitHub Release (tag + APK asset); the app checks the
Releases API first and falls back to `latest.json`.

## 📝 Changelog

### v1.7.0 - invitations, greeting cards & more menus

- **New Invitations & cards category with ten ready-made designs**: Save the
  Date (wedding), Pool Party Invite, Anniversary Dinner, Baby Shower, Grad
  Party, Housewarming, plus Birthday Wishes, Thank You, Congratulations and
  a Seasonal Greetings card with its festive border
- **More business designs**: Bistro Menu (restaurant menu flyer), Price List
  (eight-line service list), Shop Lookbook (eight-product catalog page) and
  BBQ Weekend (food-truck style flyer with deal chips)
- Every invite and card is pre-filled: swap the photo, edit the names, dates
  and RSVP chips, and share it today
### v1.6.0 - business flyers, menus & posters

- **New Business category with ten ready-made designs** for small business
  owners: Grand Opening flyer, Mega Sale story poster, Coffee House Menu,
  Glow Salon service menu, New Collection catalog page, Just Dropped product
  post, Lunch Special wide promo, Bakery Weekend story, Open House flyer and
  a Spring Glow offer post
- **Editable price & item chips**: stickers now support longer labels (up to
  26 characters) so menu lines like "Avocado Toast $9" or promo codes fit
- Designs span 1:1, 4:5, 3:4, 4:3 and 9:16 formats for feed posts, stories
  and page banners; edit the photos, words and prices, then export as PNG
### v1.5.0 - more GIF effects & fireworks

- **Four new animated effects**: fireworks (rockets bursting into radiating
  sparks), sakura petals, glossy bubbles and waving northern-lights aurora
- **Six new GIF templates**: Midnight Fireworks, Festival Night, Petal Drift,
  Sakura Days, Bubble Toast and Aurora Nights - ten animated designs in total
- **Smarter swap strip**: on a GIF design the swap strip now offers animated
  GIF layouts only, so every swap keeps the effect; plain designs still find
  the GIF layouts sorted to the end of Other sizes
### v1.4.1 - caption editor keyboard fix

- **The Captions & labels sheet now lifts above the on-screen keyboard**, so on
  designs with five or more captions every row - not just the first few - stays
  visible while you type; tapping a row also scrolls it into the visible area
- "Next" on the keyboard now moves between caption rows instead of applying
  the sheet; the last row finishes and applies
- Tap outside a field to dismiss the keyboard without closing the sheet
### v1.4.0 - animated GIF templates & GIF export
- **Six new GIF templates**: Glitter Party, Golden Hour Bokeh, Confetti Drop,
  Floating Hearts, First Snow and Shimmer Story - each with a seamless looping
  animated effect (glitter, bokeh, confetti, hearts, snow and a shimmer sweep)
  plus its own palette, layout and typography
- **GIF export**: GIF templates animate live in the editor and the export sheet,
  then save/share as a **looping animated GIF** (480 px, 24 frames at 100 ms,
  ~2.5 MB) - to the gallery, the share sheet or straight to WhatsApp,
  Instagram, Facebook or X; PNG export is untouched for every other design
- New **GIF** filter in the template library and a GIF badge on the cards
- Pure-Dart GIF encoder (global palette + dithering + LZW) - no new permissions,
  no new dependencies; still fully offline except the update check

### v1.3.2 — swap only what matches
- **The Swap layout strip now shows only templates with the same photo count**
  as the current one — no more 4×4 or 3×3 options sneaking in when you're on a
  2×2, and every tap produces a true like-for-like swap
- A small **"Other sizes"** toggle reveals all templates (nearest counts
  first) when changing the grid size is intentional; "Same size" switches back
- Header subtitle reflects the mode: "Same size only · 4 photos" / "All sizes"

### v1.3.1 — clearer updates & smarter layout swapping
- **Visible checking state**: the Updates icon spins with an accent ring while
  it checks GitHub, so the tap always feels acknowledged
- **Templates button**: the header now has a clearly labelled "Templates"
  button (replacing the cramped counter pill) — the full design count lives in
  the template library header
- **Like-for-like layout swaps**: the editor's Swap strip now leads with
  templates that hold the **same number of photos**, and every thumbnail shows
  its photo count — no more accidentally landing on a different grid size

### v1.3.0 — organise your projects
- **Rename** any saved project from its card (pencil button) — home strip and
  projects page alike, with a 40-character limit and save/cancel dialog
- **Search your projects** on the projects page — matches project names and
  template styles, with a friendly no-results state
- **Grouped by month and year**: section headers ("December 2026 · 2 projects")
  keep long libraries tidy, newest first
- **Multi-select delete**: long-press a card to start a selection sweep, tap
  more cards (or Select all), then delete them in one confirmed action

### v1.2.1 — clearer home header
- **Labels under the header icons**: "Projects" and "Updates" are now
  self-explanatory at a glance
- **The designs counter is a button**: tapping "67 designs ›" jumps straight
  into the full template library (step 1 of creating a collage)

### v1.2.0 — the projects page
- **New "Your projects" page**: a full-screen library of saved collages with
  responsive grid, empty-state onboarding and delete-with-confirmation
- Quick access from the **bookmark icon in the home header**, the strip's
  **See all** link, or when starting fresh from an empty projects page
- Lists now refresh automatically after you save or edit a project and return

### v1.1.0 — captions, stickers & saved projects
- **Editable captions & sticker labels**: polaroid notes, photo-corner chip
  labels and sticker chips can now be rewritten with per-style character
  limits, live counters and one-tap reset to the design's original words
  (Layout tab → Captions, or the ✏️ tool when a captioned photo is selected)
- **Saved projects**: bookmark button in the editor saves the full collage
  (photos, framing, border, captions, stickers, text, filter) on-device; the
  new "Your projects" strip on Home reopens or deletes them
- **Quick update access**: "Check for updates" icon button in the home header,
  next to the design counter
- Under-the-hood: per-photo caption/sticker overrides flow through canvas,
  export and project files

### v1.0.0 — first release
- 67 templates across six categories + the 9-template storyboard series
- 14 ready-made pre-filled designs with seasonal borders
- 11 border/frame themes selectable in the editor
- Pinch-to-zoom / drag-to-pan photo framing, double-tap adjust sheet
- Title & subtitle typography with 5 fonts, sizes, colours, placements
- 7 colour-mood filters, decor layers, spacing/corner controls
- PNG export (up to 1600 px) to gallery, quick-share to WhatsApp/Instagram/
  Facebook/X + system share sheet
- In-app updates via GitHub Releases

---

Made with 🧡 for the moments in between.
