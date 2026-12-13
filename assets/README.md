# BLCKVOID — Asset Drop Zone

Drop files at the exact paths below. The site picks them up on next reload —
no code changes needed. Until a file exists, a generated brutalist placeholder
renders in its place and a `SIGNAL_PENDING` placard shows on roster cards.

Everything is desaturated in CSS (`filter: grayscale(1)`), so you can supply
colour source files and they'll conform to the monochrome system automatically.
This holds in light mode too — the theme inverts around the art, not through it.

## Roster — `assets/roster/`

| File | Size | Operator |
|---|---|---|
| `janmonarch.webp` | 1000×1250 (4:5) | BV/JanMonarch — Captain |
| `boga.webp` | 1000×1250 | BV/Boga |
| `holysmurf.webp` | 1000×1250 | BV/HOLYSMURF |
| `cessyyuu.webp` | 1000×1250 | BV/cessyyuu |
| `sevx.webp` | 1000×1250 | BV/sevx |
| `tripmine.webp` | 1000×1250 | BV/tripmine |
| `node07.jpg` | 1000×1250 | NODE 07 — IGN pending (not supplied) |

**You can still drop a JPEG.** The paths in `index.html` say `.webp`
because that is what ships, but the probe retries the same name as `.jpg`
when the webp is missing — so `boga.jpg` alone resolves fine, at one extra
request. Converting is worth it when you get the chance: the six portraits
went 1026 KB → 359 KB at quality 80 with no visible change through the
`grayscale(1) contrast(1.14)` the plates are drawn under.

Operators are filed by **callsign only**. Legal names are deliberately not
recorded here or in `index.html`; if you add a plate for a new operator, name
the file after the callsign, or after the node number while the callsign is
still pending.

Subject framed upper-two-thirds — the bottom ~30% of each card sits under a
gradient scrim and behind the name plate.

`sevx.jpg` does double duty: it is also the portrait on the FOUNDER block in
ORIGIN, cropped tall on desktop and 4:3.4 on mobile. Keep his head clear of
the top edge.

The roster is laid out as a **link chart** (`.board`), not a plain grid. The
two hubs — card 1 (JanMonarch, captain) and card 5 (sevx, founder) — take the
widest spans and a permanent lit border. Cards 3, 4, 6 and 7 crop to `3/4.2`
and the two hubs to `4/5.1`, so keep headroom on all four sides.

Each card is taped at both top corners, and its top edge carries the pin the
wires anchor to, so the top ~24px of every plate sits under board furniture.

## Operator skins — `assets/operatorskins/`

| File | Operator | Cutout aspect | Where it shows |
|---|---|---|---|
| `sofiamythic.png` | SOFIA — MYTHIC | `.465` | Hero bay, far left + CONTACT, left |
| `artery.png` | ARTERY | `.782` | Hero bay, left + ORIGIN, right |
| `urbantracker.png` | URBAN TRACKER | `.699` | Hero bay, **centrepiece** + SQUAD, left |
| `mantaray.png` | MANTA RAY | `.826` | Hero bay, right + CAMPAIGNS, right |
| `vivian harris.png` | VIVIAN HARRIS | `.698` | Hero bay, far right |
| `wichtwarden.png` | WICHT WARDEN | `1.02` | CAMPAIGNS, left |

These are the **sources** and the page never loads them. What it loads is
`assets/operatorskins/cut/*.webp` — the same art with the in-game background
removed, the alpha edge feathered, capped at 1250px tall and saved as WebP
(all six together are ~535 KB, against ~3.5 MB for the source PNGs).

The first five show twice: once in the hero bay, where they stand at the full
height of the hero and overlap as a rank, and once at the edge of a section
below it — one skin per section, sides alternating. Two exceptions:

- **VIVIAN HARRIS** — there are four sections and she is the fifth skin, so
  she stays in the bay.
- **WICHT WARDEN** — the reverse. His source is a waist-high crop and the only
  cutout wider (`1.02`) than it is tall, and the bay stands full-height plates,
  so he never enters it. He takes the left gutter of CAMPAIGNS, opposite MANTA
  RAY: the log is the one section that reads as a two-sided object, which is
  why it is also the one place the one-skin-per-section rule bends. He is
  capped shorter (`--op-h`) and dropped lower (`--op-y`) than MANTA RAY, so the
  two stagger instead of mirroring, and `--op-mask-v` feathers the cut waist.

### Regenerating a cutout

Background removal is a build step, not something the page does. Any tool with
a decent alpha matte works; these were cut with
[`rembg`](https://github.com/danielgatis/rembg):

- `isnet-general-use` for the four who carry a weapon — the general
  salient-object model keeps the gun as part of the silhouette.
- `u2net_human_seg` for VIVIAN, who carries nothing and stands in front of a
  lit propeller the general model reads as part of her. The blade that survives
  in the negative space under her arm was keyed out afterwards by colour.
- `u2net` for WICHT WARDEN, **on a padded canvas**. His source is small
  (258×250) and his outstretched arm runs off the left edge of the frame;
  every model tried dropped that arm, because an object touching a border
  reads as background. Padding the canvas ~22% on all sides with
  `mode="edge"` before the matte, then cropping the alpha back to the
  original frame, recovers it. Upscale before the matte, not after — the
  matte is only ever as detailed as what it was run on.

Alpha matting (`alpha_matting=True`) is not worth reaching for on a large
plate: `pymatting` tries to allocate a fixed ~1.9 GB preconditioner and dies.
Erode-blur-reharden on the alpha, plus pushing edge pixels toward the interior
colour, gets the same clean edge without it — and the colour push is what stops
battlefield smoke surviving as a grey halo.

Then: drop matte components under 2% of the figure (airborne embers and dust),
erode the edge ~1px to shed the background fringe, feather it ~1px, and crop to
the alpha bounding box. **Crop to the figure** — both bays size a slot from its
art, so a stray transparent margin becomes a visible gap.

### Swapping a skin

1. Cut it out and save it as `cut/<name>.webp`.
2. Measure the result and write its aspect (`width / height`) into `--ar` —
   in the `.skin-slot.sN` staging block for the hero bay, and in the `.op-*`
   block for the section figure. That is the only per-image geometry there is:
   height drives each slot and the width follows, so nothing needs re-cropping
   or re-aiming by hand.
3. If it sits noticeably darker or brighter than the rest, give it a `--lift`
   (section figures) or `--skin-lift` (hero bay). The five sources sit roughly
   two stops apart, and lifting the shared `--heroskin-op` / `--secop-op` token
   far enough to rescue the darkest would blow out the brightest.

Everything else — depth, defocus, paint order, scroll drift, pointer response —
falls out of the one `--d` number per hero slot.

Both bays are decorative (`aria-hidden`), and each figure carries its own
vertical `SKIN NN` tag, so nothing appears on the page unnamed.

## Campaigns — `assets/campaigns/`

| File | Size | Event |
|---|---|---|
| `digital-dominion.jpg` | 1920×1080 | Digital Dominion |
| `campus-clash.jpg` | 1920×1080 | Campus Clash |
| `intramurals-2026.jpg` | 1920×1080 | 2026 Intramurals |

These only appear on hover, at 24% opacity behind an inverted slab.
High-contrast, busy imagery works better here than subtle shots.

## Hero — `assets/hero/`

| File | Size | Notes |
|---|---|---|
| `plate.jpg` | 2400×1400 | Optional backplate. Sits behind the wordmark, dimmed in dark mode and lifted in light mode. Keep the centre visually quiet. |

## Brand — `assets/brand/`

| File | Size | Notes |
|---|---|---|
| `image.png` | — | **The mark.** Already vectorised into the `#bv-mark` SVG symbol in `index.html`. Kept here as the source of truth. |
| `tyranids.webp` | 474×448 | The retired **TYRANIDS** claw. Shown on the left lineage plate in ORIGIN. |
| `bogavois.webp` | 720×720 | The **BOGA VOIS** crest. Shown on the right lineage plate in ORIGIN. |
| `og-cover.jpg` | 1200×630 | Link preview card for Discord / Messenger / X |

`bogavois.png` was a 1254² PNG at 991 KB standing in a plate that draws it
about 210 px tall. It is kept as the source; the page loads the 720px webp
beside it at 66 KB. `og-cover.jpg` is generated from the mark and the real
webfonts — re-render it from `index.html`'s own tokens if the brand moves.

Both lineage marks are white-on-transparent, so their plate (`.lin-mark`)
stays dark in *both* themes via `--specimen` rather than inverting with the
page. Swap either file and the plate picks it up on reload.

---

## What actually ships

The page requests 15 files out of this folder. Everything else here is a
**source** kept so a derived file can be regenerated, and none of it needs
to be uploaded:

| Keep in the repo | Upload to the host |
|---|---|
| `operatorskins/*.png` (~3.5 MB) — sources for the cutouts | `operatorskins/cut/*.webp` |
| `roster/*.png` (~8 MB) and `roster/*.jpg` (~1 MB) — originals | `roster/*.webp` |
| `brand/image.png`, `brand/tyranids-old-backup.png`, `brand/*.png` | `brand/*.webp`, `brand/og-cover.jpg` |

That is ~14 MB in the folder against ~1 MB actually served. The `.jpg`
roster files are the one grey area — the probe would fall back to them if a
`.webp` went missing, so they are harmless to upload, just never requested.

If your host deploys the whole directory, the quickest slim-down is to
publish `operatorskins/cut/`, `roster/*.webp`, `brand/*.webp` and
`brand/og-cover.jpg` and leave the rest behind.

## Changing a path

Each element carries its path **once**, in `index.html`:

```html
<article class="op" data-img-src="assets/roster/boga.jpg">
```

A JS probe loads that path and, only once it resolves, sets `--img` on the
element and adds `.has-img` (which hides the `SIGNAL_PENDING` placard). Do not
put `--img` back into the markup: a `url()` that 404s inside a `background-image`
is re-fetched on every style recalculation of that element, and the hero plate is
restyled on every parallax frame — that alone fired ~90 failed requests per page
view while the art was still pending.

The probe is **lazy and visibility-aware**:

- nothing is fetched until its element is within one viewport of the
  scroll position, so the roster never competes with the hero on first load;
- an element the current breakpoint has `display:none`'d is **not fetched at
  all**, and is picked up later only if a resize brings it back. Below 900px
  the four section figures come off and below 640px four of the five hero
  plates do, so a phone downloads one cutout instead of six.

Together that is 2.9 MB → 471 KB on a 390px viewport at first load. If you
add an element with `data-img-src`, it inherits all of this for free.

## The mark

`index.html` defines the logo once as `<symbol id="bv-mark" viewBox="0 0 200 172">`
and `<use>`s it in the nav, the hero 3D object and the footer; the boot screen
draws the same outlines as strokes before filling them. Every path paints in
`currentColor`, so the mark inverts with the theme on its own. To change the
logo, edit the symbol — every placement follows.

A stroke-only twin lives beside it as `#bv-wire`. A `<use>` cannot have its
shadow paths restyled from outside, so the hero's floating outline needs its
own symbol; if you edit `#bv-mark`, edit `#bv-wire` to match.

### The hero object

`mark3d()` stacks 26 copies of `#bv-mark` (14 under 900px, 10 under 640px) along Z inside one
`preserve-3d` subtree and tints them from `--paper` at the face to
`--m3d-deep` at the tail, so a rotation costs one matrix per frame and nothing
repaints. It answers hover, drag-with-inertia, click (a pulse that blows the
stack apart) and the arrow keys / Enter / Home when focused. The rAF is gated
on an IntersectionObserver and `document.hidden`, so it stops the moment the
hero leaves the screen. Under `prefers-reduced-motion` the idle sway, gyro and
scan sweep are all off and the object snaps rather than eases — drag and keys
still work, since that is direct manipulation rather than motion the page
chose to play.

## Themes

The site ships dark (`void`) and light (`lume`). The choice persists in
`localStorage` under `bv-theme`, and first-time visitors get whichever matches
their OS setting. All colour lives in the two `[data-theme]` blocks at the top
of the stylesheet — nothing else hardcodes a colour, so new surfaces only need
existing tokens to work in both.

## The link chart

The diagram lives in the markup, not in JS. Every node carries `data-n`, and
the hubs declare their relationships:

```html
<article class="op hub" data-n="1" data-cmd="2,3,4,5,6,7">   <!-- dashed -->
<article class="op hub" data-n="5" data-rec="1,2,3,4,6,7">   <!-- solid  -->
```

`data-rec` draws a solid line (recruited by sevx), `data-cmd` a dashed one
(called by JanMonarch). Where both hubs would link to each other the command
line is dropped, so the two never stack on one path. `wires()` measures the
rendered layout, builds the SVG, and writes each card's real degree into its
`[data-links]` slot — so a printed `LINKS 06` can never drift from the
diagram. Move a card, add a link, drop a node: nothing else needs editing.

Below 640px there is no chart. A link diagram cannot reflow, so the wires come
off and the board becomes the single-column stack it always fell back to.

## Adding an eighth operator

Copy any `<article class="op">` block in the `#squad` section, bump the
`op-idx` number and give it `data-n="8"`, then add `.op:nth-of-type(8)` rules
to the placement block in the stylesheet (grid column, grid row, `--rot`,
`--dy`) plus the two responsive blocks. Add `8` to whichever hub recruited or
calls them — the wire and both link counts follow on their own.

Also update the `07 / 07 SLOTS FILLED` line, the `OPERATORS 07 REGISTERED`
boot-log entry, the hero `OPERATORS` stat, the `07` stat tile, the `THE SEVEN`
section title and the name marquee.
