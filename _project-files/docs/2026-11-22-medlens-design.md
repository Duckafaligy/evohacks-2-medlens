# MedLens: Design (EvoHacks II, Social Good, solo entry)

Written 2026-11-22. Deadline 3:00 PM EST. The stack and feature list are fixed. This doc covers how to build it and how to keep the demo safe.

## 1. Intent and why

Patients go home with paperwork written for clinicians ("1 tab PO BID", "avoid concomitant NSAIDs"). Seniors, caregivers and people who don't read English well are the most likely to take a dose wrong. MedLens turns that paperwork into plain words, a daily schedule and a fridge card, in the browser, with no account, and without sending patient text to any server.

**Goals:** a scenario gives plain words, a schedule and label warnings in under 10 s. Every warning quotes its FDA source. Usable by a 78-year-old (Read Aloud, Large Text, ES/FR/ZH).
**Non-goals:** accounts, saving data on a server, photo OCR, dosing calculators, EHR import.
**Anti-goals:**
- Anything that reads as personal medical advice. Never "safe" or "dangerous". Say "The label for X mentions Y. Ask your pharmacist."
- A red or green verdict colour.
- Anything that can break live: a spinner that never ends, a blank panel, a CORS error.
- Patient text leaving the browser. Only drug names go to OpenFDA.

## 2. Approaches for the three hard parts

**A. Translating jargon without an LLM**
1. *Curated glossary (about 150 terms), longest-match highlighting, plus a doctor-shorthand parser* (BID/PRN/PO/q8h become a sentence). Predictable, works offline, instant.
2. In-browser model (transformers.js). New heavy dependency, slow cold start, output can't be predicted.
3. Hosted LLM. Needs a key and there is no backend.
**Pick 1.** Words not in the glossary get a grey underline: "Not in our dictionary. Ask your pharmacist."

**B. Checking interactions with OpenFDA only**
1. *Label-text cross-check:* fetch each drug's label (`openfda.generic_name`, then brand name). Search A's `drug_interactions` and `warnings` for B's generic name, brand names and class words from a small class map (ibuprofen to "NSAID"). Quote the matching sentence.
2. A static pair table only. Reliable, but not live.
3. RxNav interactions. Discontinued in 2024.
**Pick 1, with a snapshot of the same data as the offline fallback.** Hits are always phrased as "mentions", with no severity ranking.

**C. Multiple languages without a translation API**
1. *Pre-translated JSON* for UI, glossary definitions, timeline and card text.
2. Chrome's on-device Translator API. Not in every browser, so optional only.
3. A cloud translation API. Needs a key.
**Pick 1.** Pasted free text stays English, but highlighted terms show translated definitions. Read Aloud sets `utterance.lang`.

## 3. Creativity boosters (ranked by judge impact per minute)

| # | Idea | Min | New dep? | Why judges care |
|---|------|-----|----------|-----------------|
| 1 | **"Did you take it?" tap-to-check** on each timeline dose. localStorage, resets at midnight | 10 | No | Turns a document into a tool used every day |
| 2 | **"Questions for your pharmacist"**, built from interaction hits and unknown terms, printed on the fridge card | 15 | No | Safety payoff, and it reinforces the not-advice stance |
| 3 | **Family share link**: meds and schedule in the URL `#hash` (never sent to a server) | 15 | No | A caregiver opens the same schedule. **The QR version needs `qrcode` (flagged)** |
| 4 | **Doctor-shorthand chips** ("BID = twice a day"), reusing parser A1 | 10 | No | Shows original thinking at low cost |
| 5 | **Refill countdown**: pill count ÷ daily doses = "runs out about Dec 4", plus a reminder in the .ics export | 15 | No | Real adherence value |

## 4. Story (short; the user makes the video)

Persona: **a Spanish-first senior going home after a heart stay** on clopidogrel, aspirin and omeprazole, with a caregiver who lives far away. Three moments:
1. The jargon turns plain.
2. The live FDA label catches clopidogrel + omeprazole, with the quoted sentence.
3. Español + Read Aloud, then the fridge card and the share link.

## 5. Demo-safety checklist

- [ ] **Commit `labels-snapshot.json`** with today's OpenFDA results for every drug in the 3 scenarios.
- [ ] **4 s `AbortController` timeout** on every fetch. On failure, use the snapshot and show a "Saved FDA label (Nov 22)" badge. Never an endless spinner or an empty panel.
- [ ] Cache live responses in localStorage, so the second run is instant.
- [ ] **Offline test** (DevTools set to Offline): glossary, parser, timeline, i18n, print, .ics and share link all still work.
- [ ] Generic name first, then brand name, then "No FDA label found for X".
- [ ] Read Aloud: check `getVoices()` and hide the button when no voice exists for the chosen language. Test ES and ZH in Chrome on Windows.
- [ ] Print preview: the fridge card fits on 1 page.
- [ ] The disclaimer footer is shown in every language.
- [ ] The app opens with scenario 1 loaded. No console errors on the deployed Vercel URL.
- [ ] OpenFDA without a key allows 240 requests/min and 1,000/day per IP, which is enough. Don't loop requests while recording.

## 6. Decisions for the user to confirm

1. **Interaction wording:** "mentions" plus the quoted sentence, amber only, no severity levels. *Recommend: yes.*
2. **Translations are machine-drafted**, labelled "not medically reviewed", and cover UI, glossary, timeline and card only. *Recommend: yes.*
3. **QR dependency (`qrcode`):** *Recommend: ship the hash link first; add QR only if more than 20 min remain.*
4. **Drug names in the share-link hash** (never sent to a server, but visible to anyone with the link). *Recommend: accept it and note it in the README.*
5. **Open with the Senior Cardiac scenario already loaded**, not an empty paste box. *Recommend: yes.*
