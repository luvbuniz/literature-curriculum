# Handoff: American Literature & Composition — Interactive Curriculum Site

## Overview
A single-page interactive marketing/showcase site for a 27-week "American Literature & Composition" curriculum built on Universal Design for Learning (UDL). It presents the full year at a glance, lets a viewer trace how literary devices recur ("threads") across weeks, and opens a detail drawer for any week showing the lesson contents plus the *design rationale* for why that week sits where it does. It is intended as a portfolio piece — the audience is hiring managers evaluating learning-experience-design craft — so the pedagogical reasoning is deliberately surfaced, not hidden.

## About the Design Files
The files in this bundle are **design references created in HTML** — a working prototype showing the intended look, layout, and behavior. They are **not production code to copy directly.**

The prototype is authored as a "Design Component" (`.dc.html`): the markup is a template and the logic lives in a `class Component` block, both assembled and rendered by the bundled `support.js` runtime at load. **Do not ship `support.js` or the `.dc.html` format.** Treat `American Lit Curriculum.dc.html` as the source of truth for visual design, copy, data, and interaction logic, and **recreate it in the target codebase's existing environment** (React, Vue, Svelte, etc.) using that codebase's established component patterns, routing, and styling approach. If no environment exists yet, React + a CSS solution of your choice (CSS Modules, Tailwind, vanilla-extract) is a clean fit — the design uses plain inline styles with no framework dependencies.

How to read the source file:
- The big `WEEKS` array, `THREADS` object, and `PATHS` object in the `<script data-dc-script>` block are the **content data** — lift these verbatim (see Data Model below).
- The HTML between `<x-dc>` and `</x-dc>` is the **markup/layout**. `<sc-for list>` = a list map/loop; `<sc-if value>` = conditional render. Inline `style="..."` strings are the exact styles.
- `renderVals()` computes derived display values (dimming, active-path styling, ordinal labels) — replicate that logic in your components.

## Fidelity
**High-fidelity (hifi).** Final colors, typography, spacing, copy, and interactions are all specified here and in the source file. Recreate the UI pixel-perfectly. Exact hex values, font stacks, and sizes are listed in Design Tokens.

## Tech & Dependencies
- **Fonts (Google Fonts):** `Spectral` (ital 0/1, weights 400/500/600/700) for display/serif; `Hanken Grotesk` (weights 400/500/600/700) for UI/body. Load both.
- No icon library — the only "icon" is the diamond glyph `◆` (`&#9670;`) used as a brand accent, and an `✕` (`&#10005;`) close glyph.
- No images. No external JS libraries.
- All styling is inline; there are no CSS classes except three tiny helpers in a `<style>` block: `html{scroll-behavior:smooth}`, `::selection` color, and a webkit scrollbar style on the drawer (`.drawerScroll`).

## Screens / Views
This is one continuously scrolling page with a sticky header and one overlay drawer. Max content width **1160px**, centered, with **32px** horizontal padding throughout.

### 1. Sticky Header (nav)
- **Purpose:** Persistent brand + section anchors.
- **Layout:** `position:sticky; top:0; z-index:40`. Background `rgba(244,239,228,.88)` with `backdrop-filter:blur(10px)`, bottom border `1px solid #e3dccd`. Inner row: space-between, `padding:14px 32px`.
- **Left:** A 30×30 rounded square (`border:1.5px solid #221d17; border-radius:6px`) with serif "AL", then text "American Literature **& Composition**" (the "& Composition" portion in `#9b9081`, weight 500).
- **Right nav:** anchor links "Scope & sequence" (`#arc`), "The class period" (`#class`), "Differentiation" (`#approach`) — `#564e43`, 13.5px, weight 500, gap 28px — plus a "UDL" pill (`#b4452f` text, `border:1px solid #e0c4ba`, bg `#faf0ec`, `border-radius:100px`, padding `5px 11px`).

### 2. Hero (`#top`)
- **Purpose:** Set the framing and headline stats.
- **Layout:** `padding:84px 32px 64px`.
- **Eyebrow:** `◆` + "A 27-WEEK CURRICULUM, DESIGNED AROUND UNIVERSAL DESIGN FOR LEARNING" — `#b4452f`, 12.5px, weight 600, `letter-spacing:.16em`, uppercase, `margin-bottom:26px`.
- **H1:** "A year of American voices, sequenced so every learner can climb." — Spectral, weight 600, `font-size:clamp(40px,6vw,76px)`, `line-height:1.02`, `letter-spacing:-0.02em`, `max-width:16ch`.
- **Lead paragraph:** `clamp(17px,2vw,20px)`, `line-height:1.6`, `#564e43`, `max-width:60ch`. Copy: "Twenty-seven weeks of short stories, poems, and speeches — each built on a 50-minute routine, a single literary device taught in depth, and three homework paths so students self-select their challenge without ever being singled out."
- **Stat grid:** 4 cells, `repeat(auto-fit,minmax(190px,1fr))`, joined by a 1px `#e3dccd` gap-as-border trick (grid `gap:1px; background:#e3dccd; border:1px solid #e3dccd; border-radius:14px; overflow:hidden`; each cell bg `#fffdf8`, padding `24px 26px`). Each cell: big Spectral number (40px, weight 600) + 13.5px `#6f675b` caption. Values: **27** "weeks, each a complete unit"; **50 min** "a six-part class routine"; **3** "differentiated paths every week"; **20+** "literary devices, spiraled". (In the numbers, the unit suffixes "min" and "+" are `#9b9081`, 20px.)

### 3. Scope & Sequence (`#arc`) — the centerpiece interaction
- **Purpose:** Show the whole year and let the viewer trace a device "thread" across weeks.
- **Section bg:** `#efe9db`, top border `1px solid #e3dccd`, `padding:72px 32px 80px`.
- **Header:** eyebrow "◆ Scope & sequence"; H2 "The whole year, and the threads running through it." (Spectral 600, `clamp(28px,3.6vw,42px)`, `line-height:1.08`, `letter-spacing:-0.015em`, `max-width:22ch`); intro paragraph (16.5px, `#564e43`, `max-width:62ch`).
- **Thread filter chips:** A wrapping flex row, `gap:9px`. The first chip is "The full arc" (the default / unfiltered state); the rest are one chip per thread: Symbolism, Metaphor, Irony, Foreshadowing, Minimalism, Dystopia, Humor. Chip base: `cursor:pointer; font-size:13px; weight:600; padding:8px 15px; border-radius:100px`. **Inactive:** bg `#fffdf8`, color `#564e43`, `border:1px solid #ddd3c0`. **Active:** bg `#b4452f`, color `#fff`, border `#b4452f`. Hover (inactive): border + text → `#b4452f`. Only one chip active at a time; clicking the active chip toggles back to "full arc".
- **Caption line:** below the chips, an italic Spectral line (15px, `#6a5f51`, `max-width:74ch`). Default text: *"Twenty-seven weeks, ordered so each text builds on the last. Pick a thread above to watch a single device return across the year."* When a thread is active, it shows that thread's `note` followed by ` (N weeks highlighted)`.
- **Week grid:** `display:grid; grid-template-columns:repeat(auto-fill,minmax(212px,1fr)); gap:14px`. One tile per week (27 total).
  - **Tile card:** a `<button>`, full width, left-aligned, `background:#fffdf8; border:1px solid #e3dccd; border-radius:12px; padding:16px 16px 17px; min-height:158px; display:flex; flex-direction:column; gap:9px; position:relative; overflow:hidden`. Transition on box-shadow/transform/border-color .2s. **Hover:** `transform:translateY(-3px); box-shadow:0 10px 26px rgba(40,30,15,.10); border-color:#cdbfa6`.
  - **Tile contents (top→bottom):** a row with `WEEK NN` eyebrow (11px, weight 700, `letter-spacing:.13em`, `#a99f8d`, zero-padded number) and, *only when the tile is part of the active thread*, an order badge on the right (e.g. "1st of 4" — 10.5px, weight 700, `#b4452f`, bg `#faf0ec`, `border:1px solid #ecd6cd`, `border-radius:100px`, padding `2px 7px`). Then the text/work **title** (Spectral 600, 18px, `line-height:1.18`). Then **author** (12.5px, `#8a8073`; weeks 26–27 have no author, show "Reflection & presentations"). Then **theme** (12.5px, `#6f675b`, `flex:1` to push the chips down). Then a wrapping row of **device chips** (11px, `#7a7163`, bg `#f1ece0`, `border:1px solid #e6ddcc`, `border-radius:6px`, padding `2px 8px`).
  - **Threaded accent:** when the tile belongs to the active thread, a 3px-wide `#b4452f` bar is absolutely positioned along the tile's left edge (`left:0; top:0; bottom:0`).
  - **Dimming:** the tile is wrapped in a `<div style="opacity:…; transition:opacity .3s">`. When a thread is active and the week is NOT in it, opacity = **0.26**; otherwise **1**.
  - **Click:** opens the detail drawer for that week (and resets the homework path to "A").

### 4. The Class Period (`#class`)
- **Purpose:** Explain the fixed 50-minute, six-part daily routine.
- **Layout:** top border `1px solid #e3dccd`, `padding:72px 32px 80px`, default page bg (`#f4efe4`).
- **Header:** eyebrow "◆ Inside the 50 minutes"; H2 "One predictable routine, repeated every single day."; intro paragraph (about predictability as an accessibility feature).
- **Proportional bar:** a `display:flex; height:64px; border-radius:12px; overflow:hidden; border:1px solid #e3dccd` row of 6 segments whose `flex` values equal their minutes (5/15/10/10/5/5). Colors and labels in order: 5 → `#e9d8b0` (text `#6b5a30`); 15 → `#b4452f` "15 · Slide presentation" (white); 10 → `#c98a4a` (white); 10 → `#7a9a6f` (white); 5 → `#8a8073` (white); 5 → `#c9bfa9` (text `#5a5142`). Segment labels 12–12.5px weight 700.
- **Detail cards:** a `repeat(auto-fit,minmax(244px,1fr))` grid using the same 1px-gap-border trick, cells bg `#fffdf8`, padding `22px 24px`. Six cards, each: a row with an 11×11 `border-radius:3px` color swatch (matching the bar color) + bold 15px title + right-aligned Spectral minutes (`#9b9081`); then a 13.5px `#6f675b` description. Cards: **Opening & check-in** 5m; **Slide presentation** 15m ("Author, story context, the device of the week, and guided reading excerpts."); **Discussion** 10m; **Classwork & activities** 10m; **Grammar instruction** 5m; **Homework prep & preview** 5m. (Exact copy is in the source file.)

### 5. Differentiation / Approach (`#approach`) — dark section
- **Purpose:** Present the UDL differentiation model and standing accommodations.
- **Layout:** `background:#221d17; color:#f4efe4`, top border `1px solid #e3dccd`, `padding:76px 32px 84px`.
- **Header:** eyebrow "◆ Differentiation, by design" in `#e0916f`; H2 "Three paths every week, so no one is singled out." in `#fcfaf5`; intro paragraph in `#c7bfb0`.
- **Three path cards:** `repeat(auto-fit,minmax(260px,1fr))` grid, gap 18px. Each card bg `#2c2620`, `border:1px solid #3c352c`, `border-radius:14px`, padding `26px 26px 28px`, with a 3px colored **top border** matching the path. Each: a 34×34 rounded square badge with the letter (Spectral 700, 17px) + a label, then a description.
  - **A — Analytical**, badge bg `#6f9fd0` (text `#15273a`), top border `#6f9fd0`. "Essay and analysis tasks for students ready to take on abstract literary work."
  - **B — Creative**, badge bg `#e0916f` (text `#3a1d12`), top border `#e0916f`. "Story, dialogue, or artistic response for expression-oriented learners."
  - **C — Scaffolded**, badge bg `#8fb586` (text `#1d2e18`), top border `#8fb586`. "A structured worksheet with word banks and sentence starters for students who need support."
  - Label text `#fcfaf5` weight 600 16px; description `#bcb3a4` 14px line-height 1.6.
- **Two lists** (`repeat(auto-fit,minmax(280px,1fr))`, gap 48px):
  - **"Multiple means of expression"** (Spectral 600 21px `#fcfaf5` + `#9c9384` subhead): wrapping pill row — pills `#e7dfce` text, `border:1px solid #443c32`, `border-radius:100px`, padding `6px 13px`: *Traditional writing · Visual representations · Verbal explanations · Creative interpretations · Physical demonstrations*.
  - **"Supports, always available"**: a two-column grid (`1fr 1fr`, gap `9px 22px`) of 8 items, each a `◆` (in `#e0916f`) + label (`#d7cfbe`, 13.5px): *Sentence starters · Visual anchor charts · Partner support options · Extended time as needed · Choice in expression format · Movement breaks built in · Quiet processing spaces · Technology aids available*.

### 6. Footer
- Top border `1px solid #e3dccd`, `padding:34px 32px`, space-between row. Left: "American Literature & Composition · A UDL curriculum design" (13px `#8a8073`). Right: "◆ Learning experience design by Amy Sullivan" (diamond in `#b4452f`).

### 7. Week Detail Drawer (overlay)
- **Trigger:** clicking any week tile. **Dismiss:** clicking the scrim or the ✕ button.
- **Container:** `position:fixed; inset:0; z-index:60; display:flex; justify-content:flex-end`.
- **Scrim:** absolute, `inset:0`, `background:rgba(28,22,14,.42)`, `backdrop-filter:blur(2px)`, fades in (`@keyframes scrimIn`, .25s).
- **Panel:** `width:min(580px,100%)`, full height, `overflow-y:auto`, `background:#f7f3ea`, `box-shadow:-20px 0 60px rgba(28,22,14,.28)`. Slides in from the right: `@keyframes panelIn { from {transform:translateX(36px); opacity:0} to {translateX(0); opacity:1} }`, `.32s cubic-bezier(.2,.7,.3,1)`. Custom scrollbar (`.drawerScroll`).
- **Sticky drawer header:** `position:sticky; top:0`, bg `rgba(247,243,234,.92)` blur, bottom border `1px solid #e6ddcc`, padding `18px 30px`. Left: `WEEK NN` (11.5px weight 700 `#b4452f`) + theme (12.5px `#9b9081`). Right: a 32×32 close button (`border:1px solid #ddd3c0`, bg `#fffdf8`, `border-radius:8px`; hover → border+text `#b4452f`) with ✕.
- **Body** (`padding:28px 30px 56px`), in order:
  1. **Title** (Spectral 600, 30px, `line-height:1.1`) — the text/work name.
  2. **Author** (when present): italic Spectral, 15px, `#8a8073`.
  3. **Device chips:** weight-600 chips, `#8a3a27` text, bg `#f6e7e1`, `border:1px solid #ecd0c6`, `border-radius:7px`, padding `5px 11px`.
  4. **Grammar focus** (when present): 13.5px `#6f675b`, label "Grammar focus —" in `#a99f8d`.
  5. **Discussion** (when present): uppercase section label (11.5px weight 700 `letter-spacing:.13em` `#a99f8d`), then a numbered list — each row a 22×22 rounded chip (bg `#efe7d8`, `#9b8a6e`) with the number + question text (14.5px, `#3f382e`).
  6. **Classwork stations** (when present): same section label, then a 2-column grid (`1fr 1fr`, gap 10px) of cards (bg `#fffdf8`, `border:1px solid #e6ddcc`, `border-radius:10px`, padding `13px 14px`, 13px). Each station string is split at the first ":" — the part before is bold `#221d17`, the rest (including the colon) is `#4a4338`.
  7. **Differentiated homework** (when present): section label "Differentiated homework — choose a path", then a 3-button segmented toggle (`display:flex; gap:7px`). Each button is `flex:1`, column layout, padding `11px 8px`, `border-radius:10px`: shows the letter (Spectral 700) over the type. **Inactive:** bg `#fffdf8`, color `#7a7163`, `border:1px solid #ddd3c0`. **Active:** bg + border = that path's color (A `#34618e`, B `#b8553a`, C `#4e7d5a`), text white. Below the toggle, a result card: bg `#fffdf8`, `border:1px solid #e6ddcc`, **left border 4px in the active path's color**, `border-radius:10px`, padding `16px 18px`. Inside: "PATH X · Type" eyebrow (11.5px weight 700, colored with the path color), the task text (15px `#332d24`), and the path's standing note (12.5px `#8a8073`).
  8. **Presentation/Portfolio requirements** (weeks 26–27 only, in place of homework): section label = `reqTitle`, then a list of `◆`-bulleted items (14px `#3f382e`, diamond `#b4452f`).
  9. **The class period** (weeks 26–27 only): section label, then a stacked list (1px-gap-border, cells `#fffdf8`, padding `11px 15px`) of segment name + Spectral minutes (`#9b8a6e`).
  10. **Design rationale** (always, last): a callout card bg `#efe7d6`, `border:1px solid #e2d7bf`, `border-radius:12px`, padding `20px 22px`. Header "◆ Why it's sequenced here" (11.5px weight 700 `letter-spacing:.13em` `#9b8a6e`, diamond `#b4452f`). Body is the week's `note` rendered as italic Spectral, 16px, `line-height:1.6`, `#4a4034`.

## Interactions & Behavior
- **Header anchors** scroll smoothly to `#arc`, `#class`, `#approach` (`html { scroll-behavior:smooth }`).
- **Thread chip click:** sets active thread; clicking the already-active chip clears it. Active thread re-styles the chip, updates the caption, lights matching week tiles (full opacity + left accent bar + ordinal badge), and dims the rest to 0.26 opacity.
- **Week tile click:** opens the drawer for that week and resets the active homework path to "A".
- **Drawer dismiss:** click scrim OR the ✕ button.
- **Homework path toggle:** switches A/B/C; updates the segmented button styling, the result card's task text, eyebrow, left border color, and the standing note. State is per-open (resets to A each time a week opens).
- **Animations:** scrim fade-in .25s; panel slide-in .32s `cubic-bezier(.2,.7,.3,1)`; tile hover lift `translateY(-3px)` + shadow .2s; opacity transition .3s on dimming; chip/button color transitions .18s.
- **Responsive:** layout is fluid via `auto-fit/auto-fill` grids and `clamp()` type. The drawer is `min(580px,100%)` so it goes full-width on narrow screens. No separate mobile breakpoints are defined — verify and tune for small screens in implementation.

## State Management
Three pieces of UI state (in the prototype, fields on the component):
- `thread` — the active thread key (one of the `THREADS` keys) or `null` for "full arc".
- `open` — the week number whose drawer is open, or `null` when closed.
- `path` — the active homework path, `'A' | 'B' | 'C'`; reset to `'A'` whenever a new week opens.

Derived per render: each tile's `opacity`, `threaded` flag, and ordinal label ("1st of 4") from `thread` + `THREADS`; the drawer's resolved content from `open` + `WEEKS`; the active path card from `path` + `PATHS`. No data fetching — all content is static and embedded.

## Data Model (lift verbatim from the source file)
- **`WEEKS`** — array of 27 objects. Fields: `week` (number), `theme`, `text` (the work's title), `author` (string or `null` for weeks 26–27), `devices` (string[]), `grammar` (string or `null`), `discussion` (string[] or `null`), `stations` (string[] or `null`, each `"Title: rest"`), `homework` (`{A,B,C}` strings or `null`), and the design `note` (string, always present). Weeks 26–27 additionally have `structure` (`[{segment, minutes}]`), `reqTitle`, and `reqs` (string[]).
- **`THREADS`** — object keyed by thread id; each `{ label, weeks: number[], note }`. The threads and their weeks: Symbolism [2,6,22,25]; Metaphor [1,4,16]; Irony [2,9,23]; Foreshadowing [7,22]; Minimalism [8,12]; Dystopia [14,25]; Humor [11,13,17,20]. The ordinal badge ("Nth of M") comes from a week's index within its thread's `weeks` array.
- **`PATHS`** — `{ A:{type:'Analytical', note, color:'#34618e'}, B:{type:'Creative', note, color:'#b8553a'}, C:{type:'Scaffolded', note, color:'#4e7d5a'} }`. (Note: the dark *section* path cards use slightly lighter badge colors tuned for the dark background — A `#6f9fd0`, B `#e0916f`, C `#8fb586` — while the drawer toggle/result uses the `PATHS` colors above. Keep both.)

## Design Tokens
**Colors**
- Page bg (warm paper): `#f4efe4`
- Section bg (arc): `#efe9db`
- Surface / card: `#fffdf8`
- Drawer bg: `#f7f3ea`
- Rationale callout bg: `#efe7d6` (border `#e2d7bf`)
- Ink (primary text): `#221d17` — also the dark section bg
- Body text: `#564e43`
- Muted text: `#6f675b`; lighter muted: `#8a8073`; faint/eyebrow muted: `#9b9081` / `#a99f8d`
- Hairline / border: `#e3dccd`; warmer border on cards: `#e6ddcc`; chip border `#ddd3c0`
- **Primary accent (terracotta):** `#b4452f`; on dark bg use `#e0916f`; deep accent text `#8a3a27`
- Accent chip bg (light): `#faf0ec` (border `#e0c4ba` / `#ecd6cd`); device chip bg `#f1ece0` (border `#e6ddcc`)
- Path A `#34618e` (dark-section badge `#6f9fd0`); Path B `#b8553a` (dark-section `#e0916f`); Path C `#4e7d5a` (dark-section `#8fb586`)
- Class-period segment colors: `#e9d8b0`, `#b4452f`, `#c98a4a`, `#7a9a6f`, `#8a8073`, `#c9bfa9`
- Dark section: bg `#221d17`, card `#2c2620`, border `#3c352c`/`#443c32`, headings `#fcfaf5`, body `#bcb3a4`/`#c7bfb0`, subhead `#9c9384`, list text `#d7cfbe`

**Typography**
- Display/serif: **Spectral** (400–700, plus italic). Used for H1/H2/H3, big numbers, work titles, the italic rationale text, and minutes.
- UI/body: **Hanken Grotesk** (400–700). Body line-height ~1.55.
- Sizes: H1 `clamp(40px,6vw,76px)` / `ls -0.02em`; H2 `clamp(28px,3.6vw,42px)` / `ls -0.015em`; lead `clamp(17px,2vw,20px)`; drawer title 30px; work-title (tile) 18px; eyebrows 11–12.5px weight 600–700 `letter-spacing:.13em–.16em` uppercase; body 13.5–16.5px.

**Radii:** pills `100px`; cards/sections `12–14px`; chips `6–7px`; small badges `3–8px`.
**Shadows:** tile hover `0 10px 26px rgba(40,30,15,.10)`; drawer `-20px 0 60px rgba(28,22,14,.28)`.
**Spacing:** content max-width `1160px`; section padding `~72–84px` vertical, `32px` horizontal; drawer padding `28px 30px 56px`. The "1px gap-as-border" grid trick (grid `gap:1px` over a `#e3dccd` background with `overflow:hidden`) is used for the stat grid, class-period card grid, and the drawer structure list.

**Glyphs:** diamond `◆` (`&#9670;`) brand accent; close `✕` (`&#10005;`).

## Assets
None — no images, icons, or fonts beyond the two Google Fonts (Spectral, Hanken Grotesk). The diamond/close marks are Unicode glyphs. If your codebase has an icon system, you may substitute equivalent icons but the diamond is a deliberate brand motif.

## Files
- `American Lit Curriculum.dc.html` — the full design source: markup template + logic class + the `WEEKS` / `THREADS` / `PATHS` data. **This is the reference of record.**
- `support.js` — the prototype runtime that renders the `.dc.html` format. Included only so the prototype opens in a browser for reference. **Do not port or ship this.**

To preview the prototype as-is, serve this folder and open `American Lit Curriculum.dc.html` in a browser (it loads `support.js` from the same directory).
