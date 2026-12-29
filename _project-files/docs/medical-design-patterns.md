# MedLens: design patterns from medical sites

Captured 2026-11-22, desktop 1440 wide. Script: `evohacks-2-medlens/tools/study-sites.mjs` (+ `study-medlens-filled.mjs` for MedLens with the "Diabetes + Blood Thinner" example loaded). Screenshots are in `evohacks-2-medlens-design/refs/`.

- **Analysed:** NHS medicines page (metformin), MedlinePlus drug page (metformin), and MedLens Today, Safety, Cabinet and Calendar, both empty and filled.
- **Blocked or useless:** Mayo Clinic ("Access Denied"), GoodRx (bot wall), and Cleveland Clinic (the drug URL went to a 404, so only its footer shows).
- **Captured but not studied:** One Medical and Zocdoc. They are marketing pages, not drug pages.

Rule: we take patterns only. No logos, names, wordmarks or house colours. NHS's yellow "Important" box becomes our caution-soft, because the brand has no yellow.

## What MedLens already does well (keep)
- There is a "Call your doctor right away if…" block on Safety, with a 911 line.
- Each severity card has a badge and a "From the FDA label" link.
- The date reads "Sunday, Nov 22", and Today has a timeline with a "Now" line.

These are the right ideas. The gaps are mostly hierarchy and trust signals.

## Top 10 changes, ranked by visual impact per minute

### 1. Urgent callout with a solid header band (≈10 min)
**From:** NHS "Call 111 if:" box, a red header band above a white body, and NHS "Speak to a pharmacist or doctor if:", the same shape in blue.

**Where:** Safety, the "Call your doctor right away if…" block (`views/Safety.jsx`, strings in `data/redflags.js`). Today could also show a 1-line version when a High-risk pair exists.

**Spec:**
- Wrapper: `rounded-[10px] overflow-hidden border border-line bg-surface`.
- Header band: `bg-danger text-white px-6 py-3.5 text-[1.375rem] font-semibold`. It reads "Call your doctor right away if:", with no ellipsis.
- Body: `px-6 py-5 space-y-3 text-body leading-[1.6] max-w-[65ch]`. Each drug line has the name in `font-semibold`.
- Pull 911 out of the list into its own row, separated by `border-t border-line pt-4`:
  - Icon: 20px phone in a `size-9 rounded-full bg-danger-soft text-danger grid place-items-center`.
  - Text: "Call 911" `font-semibold text-danger text-lead`, then " if you have trouble breathing or your face or throat swells." in ink.
  - Make it an `<a href="tel:911">`.
- Second box, same shape with an `bg-info` header: "Talk to a pharmacist if:", for side effects that don't go away.

### 2. Left-rule severity cards instead of full tinted boxes (≈8 min)
**From:** NHS inset text (blue left rule on white, "If you're told to go to A&E…") and MedlinePlus's thin red-bordered "IMPORTANT WARNING".

**Where:** Safety pair cards (High / Low monitor), and the Today risk banner.

**Spec:**
- Card: `bg-surface border border-line border-l-[6px] border-l-danger rounded-[10px] px-6 py-5`. Moderate uses `border-l-caution`; Low uses `border-l-info`.
- Keep the soft tint only on the badge, not the whole card. Badge: `inline-flex items-center gap-1.5 h-7 px-2.5 rounded-[6px] bg-danger-soft text-danger text-small font-semibold`, plus a 14px icon (alert-triangle / info).
- Badge text is sentence case ("High risk"), never all-caps.
- Title row: `text-h3 font-semibold`. Drug strengths go in `font-mono text-[0.9375rem] text-ink-2` ("81 mg").
- Action line on the right ("Ask pharmacist before combining"): moves below the body as a `text-small font-semibold text-danger` row with a right-arrow icon, so it doesn't fight the title.

### 3. Trust line on every FDA-derived block (≈6 min)
**From:** the MedlinePlus footer ("Last Revised - 10/15/2026") with publisher attribution, and NHS page review dates.

**Where:** under each "FDA label summaries" card, each Safety pair card, and the cabinet detail.

**Spec:**
- Line: `mt-4 pt-3 border-t border-line flex items-center gap-2 text-small text-ink-2`.
- Icon: 16px shield-check in `text-safe`.
- Text: "Source: U.S. FDA drug label · Checked Sun, Nov 22, 1:15 PM". Use the openFDA `effective_time` when present: "Label updated Mar 4, 2025".
- Remove the green "openFDA live" pill from the card title row. It wraps badly ("openFDA / live" breaks across 2 lines on Aspirin and Metformin) and reads as a tech badge, not as trust.
- Page-level line under the Safety H1: "Checked against U.S. FDA labels via openFDA. Not a substitute for your pharmacist."

### 4. Fix the FDA label summaries: sentence case, no raw label text (≈8 min)
**From:** NHS and MedlinePlus never show raw label syntax. They use plain lists and short paragraphs.

**Where:** Safety, "FDA label summaries" grid.

**Spec:**
- Strip `[see …]`, `•` and shouting caps. Run `s.replace(/\[see[^\]]*\]\s*\.?/gi,'')`, then sentence-case any run of ≥2 ALL-CAPS words. Show "Warning: bleeding risk" as a `font-semibold text-danger` lead-in.
- Clamp to 4 lines (`line-clamp-4`) and add a "Read more" disclosure.
- Grid: `grid gap-4 md:grid-cols-2`. Two columns give about 60ch per card; three columns are too narrow and leave the orphan Omeprazole card.
- Card heading: `text-lead font-semibold`. The strength goes on the same line in mono `text-ink-2`, which stops "81 / mg" wrapping.

### 5. Reading width and type rhythm (≈5 min)
**From:** NHS has a single ~640px column, 19px body, 1.47 line-height, and 48/32 heading spacing. MedlinePlus is dense and is the counter-example.

**Where:** global prose inside the Safety, Translate and Scan results.

**Spec:**
- Prose containers: `max-w-[65ch]`. Body `text-body leading-[1.6]`.
- Heading spacing: `h2: mt-12 mb-4`, `h3: mt-8 mb-3`, paragraphs `mb-4`.
- Lists: `list-disc pl-6 space-y-2 marker:text-ink-2`.
- Full-width paragraphs today run about 120ch on Safety at 1440. Cap them.

### 6. Common vs serious side effects split (≈8 min)
**From:** NHS "Common side effects" (plain list), then "Serious side effects" (list plus an urgent box), and MedlinePlus's two-tier "may cause side effects" / "can be serious".

**Where:** the medicine detail and Translate result; the Cabinet card expanded state.

**Spec:**
- Two stacked sections, `h3` "Common side effects" and `h3` "Serious side effects, get help".
- Common: a plain `list-disc` in ink, plus a single info line: "These often ease in 1–2 weeks."
- Serious: list items each get a 16px `text-danger` dot, then feed directly into callout #1.

### 7. "How to take it" dose block (≈7 min)
**From:** NHS "How to take" and "If you miss a dose" / "If you take too much" sub-sections. These are the most-read parts of a medicine page.

**Where:** Cabinet card detail, and the Scan result after parsing.

**Spec:** a 3-cell definition grid, `grid grid-cols-3 gap-px bg-line rounded-[10px] overflow-hidden border border-line`.
- Each cell: `bg-surface p-4`.
- Label: `text-small text-ink-2`.
- Value: `text-lead font-semibold`, with numbers in `tabular-nums`.
- Cells: "Dose / 1 tablet (5 mg)", "When / 6:00 PM", "With food / Yes".
- Below the grid, two short rows with 20px icons: "Missed a dose?" and "Took too much?". The second links to Poison Control `tel:18002221222`, shown as "1-800-222-1222", in `font-semibold text-primary`.

### 8. Cabinet card polish: numbers, refill status, hover (≈6 min)
**From:** MedlinePlus definition-list clarity, plus general clinical dashboards.

**Where:** `views/Cabinet.jsx`.

**Spec:**
- Strength next to the name: `font-mono text-ink-2 text-[0.9375rem]`, instead of on its own line.
- "Pills left" value: `text-h3 font-semibold tabular-nums`. When there are 7 days or fewer left, add a caution badge "Refill soon" (`bg-caution-soft text-caution rounded-[6px] h-6 px-2 text-small font-semibold`).
- "Refill by Dec 22" becomes "Refill by Tue, Dec 22". Format: `toLocaleDateString(lang,{weekday:'short',month:'short',day:'numeric'})`.
- Card hover: `transition-[border-color,box-shadow] duration-150 hover:border-control hover:shadow-[0_1px_2px_rgba(15,27,45,.06),0_4px_12px_rgba(15,27,45,.06)]`. Don't move the card on hover.
- Icon tile: `size-10 rounded-[10px] bg-primary-soft text-primary` with a 20px icon, centred on the title's cap height (`items-center`).
- Cards with no interactions get a quiet `text-small text-safe` row: "No known interactions in your cabinet".

### 9. Breadcrumb and page-header pattern, no eyebrow (≈4 min)
**From:** NHS breadcrumb "Home › Health A to Z › Medicines A to Z" above the H1.

**Where:** Safety currently has the eyebrow "openFDA label cross-check" above the H1, which the house rules forbid.

**Spec:**
- Delete the eyebrow and move that fact into the trust line (#3).
- Inner pages (medicine detail, Translate result) get a breadcrumb: `nav aria-label="Breadcrumb"`, `text-small text-ink-2 flex gap-2`, links in `text-primary underline underline-offset-4 decoration-1`, and a 14px chevron separator in `text-control`. Example: "My Cabinet › Warfarin 5 mg".
- H1: `text-h1 font-semibold tracking-[-0.02em] mb-2`. Then a lead paragraph `text-lead text-ink-2 max-w-[60ch]`, the way NHS opens with a 1-sentence summary under the H1.

### 10. Empty states that teach (≈6 min)
**From:** NHS's plain-language lead sentences, applied to our empty states.

**Where:** Today, Safety and Cabinet when the user has no medicines.

**Problem:**
- The current empty Safety panel is one sentence and a button inside a large gradient box.
- Example buttons wrap awkwardly. "Diabetes + Blood Thinner" drops alone to a second row.

**Spec:**
- Panel: `bg-surface border border-dashed border-control rounded-[14px] p-10 text-center max-w-[560px] mx-auto`.
- Icon: 40px line icon in `text-primary` inside `size-16 rounded-full bg-primary-soft`.
- Title: `text-h3 font-semibold mt-4`.
- 1 line of explanation, `text-body text-ink-2 max-w-[44ch] mx-auto`. Safety: "Add two or more medicines and we'll check them against U.S. FDA labels."
- Primary button "Scan a label".
- Then a `text-small text-ink-2` line "Or try an example:" with the examples as text links (`text-primary underline-offset-4 hover:underline`), separated by " · ". They are no longer 3 equal outline buttons.

## Small-detail polish (each under 3 min)
- **Focus ring:**
  - Current: `outline 3px primary, offset 2px`.
  - Problem: the `border-radius: 6px` on `:focus-visible` changes the element's own radius.
  - Fix: remove it and use `outline-offset: 3px`. For red cards use `outline-color: var(--color-danger)` via `.danger :focus-visible`.
- **Badge system (one recipe):** `h-6 px-2 rounded-[6px] text-[0.8125rem] font-semibold inline-flex items-center gap-1`, with a 12px icon.
  - Tones are soft background plus strong text: safe, caution, danger, info.
  - The sidebar count badge (Safety "1"): `min-w-5 h-5 rounded-full bg-danger text-white text-[0.75rem] tabular-nums`. That is already close, so just add `tabular-nums`.
- **Icons:**
  - Sizes: 20px in nav and buttons, 16px inline with small text, 14px in badges.
  - Stroke: 1.75 everywhere.
  - Alignment: `shrink-0`, and align to the first text line with `mt-[0.15em]` when the text wraps (redflags list, timeline rows).
- **Numbers and dates:**
  - All doses, counts and times use `tabular-nums`.
  - Times read "8:00 AM", with a regular space and no leading zero.
  - Dates read "Sun, Nov 22" in compact spots and "Sunday, Nov 22" in the header.
  - Countdown "4h 45m": keep it, add a `title` with the absolute time.
- **Tables (if dose and history tables appear):**
  - `w-full text-left border-collapse`.
  - `th`: `text-small text-ink-2 font-semibold border-b border-line py-2`, sentence case.
  - `td`: `py-3 border-b border-line`, with numbers right-aligned in `tabular-nums`.
  - Row hover `bg-canvas`. No zebra stripes (NHS and MedlinePlus use plain ruled rows).
- **Links in prose:** `text-primary underline underline-offset-4 decoration-1 hover:decoration-2`. Both NHS and MedlinePlus underline all body links, which helps seniors.
- **"Now" line on Today:** keep it red. Add an 8px dot at the left edge and make the label "Now · 1:15 PM" so it doesn't repeat the 1:15 PM in the time column.
- **Calendar "0% on time" in green is wrong** when nothing has been taken yet. Show `text-ink-2` "No doses logged yet" until a first dose; use green only when the value is 80% or more.
- **Footer:**
  - Add the NHS-style emergency line as the first row: "In an emergency, call 911." in `font-semibold`. `SiteFooter.jsx` already has this string, so reuse it in the app footer.
  - Add "Medicine data: U.S. FDA labels via openFDA. Last checked Sun, Nov 22."
  - Use `border-t border-line pt-6 mt-16 text-small text-ink-2`.
- **Hover states:** buttons `hover:bg-[#143D8E]` (primary, about 8% darker); outline buttons `hover:bg-canvas`. Transition `150ms var(--ease-calm)`.

## Do not copy
NHS blue header bar, NHS logo/lozenge, NHS yellow "Important" tag, MedlinePlus caduceus/green wordmark, any institution name in UI copy. Patterns above are generic (callout boxes, inset rules, breadcrumbs, review dates) and are common across public-health sites.
