# Kimcast | 14 December 2026
Source of record for https://boleary1599-wq.github.io/Kimcast/ (repository boleary1599-wq/Kimcast). Master Bible Index entry “Kimcast — novel discussion tool”.

## Baseline
At 0d9fdbd, index.html contains the original discussion framework in aiInstructions, render and validateNovel. The teacher and adult reader have finished the book. The reader steers unscripted English conversation. The original 5 × 6 banks use recall then interpretation, optional suggested answers, editable questions and saved discussion trails. Preserve existing banks, notes, local storage and Firebase sync. Keep synopsis, Pod Lesson planning in podlesson.html, quotes and cover gallery.

## Approved revision
Show three main characters followed by Everyone else. Only Actions and Relationships rows. Ask philosophical questions grounded in the novel, mostly “What if…?” Keep interpretations open and distinguish imagined alternatives from events. Retain vocabulary as a separate resource. Use the original bank order for older books and keep their original questions recoverable. Test navigation, old and new imports, editing and mobile layout. Independently review prompts against these requirements.

## Verified checkpoint | Edition 07
00c4a84 published. Live signed-in Bonjour Tristesse showed Cécile, Raymond, Anne and Everyone else in both rows, with synopsis, quotes, covers and Podlesson retained. Local Chromium at 375 px passed both bank formats, navigation, answer reveal and edit persistence with Firebase isolated. No live account writes tested.
New AI instructions request 64 scene-based prompts with answers, six or more What if questions per set of eight. Editorial review found older banks cannot reliably infer counterfactual scenes from recall questions. Keep originals in the expandable archive. Frankenstein has bespoke prompts. Other legacy books use reusable name-based questions until individually edited or replaced. Future priority is book-specific adaptation.


14 December 2026 · 1945df5 — Verified source label “Make prompt” on the discussion bank button and its help text. The existing prompt generator and import workflow are unchanged.

## 14 December 2026 · Published and verified
Masthead scaled to 80% at full width. Make prompt requests exactly 10 vocabulary items and 20 continuous quotations of 5–50 words each. Import checks apply to supplied resources. Existing books show the first 10 terms and in-range quotations, with saved data intact. Chromium tested at 320, 375, 750, 1024 and 1440 px. Four- and five-column question fixtures passed. Quotes of 5 and 50 words passed, 1, 4 and 51 failed as intended. Vocabulary counts of 9, 11 and 30 failed as intended. Firebase isolated. Live f0ff1aa verified in Chrome. Banner 417 to 333 px, Make prompt confirmed both limits. Saved Murakami bank shows 10 terms and zero eligible quotations. Replacement quotations outstanding.

## 14 December 2026 · Murakami import recovery
The rejected payload had an empty people array. Never package a status message as a bank. Release f0ff1aa1 validateNovel accepted a structural fixture using Tsukuru, Eri, Sara, Everyone else and eight keys. Its checkResources accepted twenty selected English passages checked against published excerpts and quotation sources. These tests do not establish a live import. No saved book changed. Verify the selected title before replacing existing discussion history.

## 14 December 2026 · Published title and quote revision
47bb071 deployed successfully via GitHub Pages. Search input is a clue. Make prompt requests a verified published title and separate author. The Murakami title variants including “colourless tatsuki years of murakimi” resolve to Colourless Tsukuru Tazaki and His Years of Pilgrimage on refresh/import. Keep history and recent selections, skip collisions. Other titles rely on AI identification. New quote resources require 5–10 entries, each 5–50 words. Show up to ten eligible saved entries without deleting older data. Vocabulary remains ten. Node tests with simulated DOM and isolated Firebase verified migration, session retention, reimport, quote count boundaries 4/5/7/10/11/20, word boundaries 4/5/50/51 and vocabulary 9/10/11. Signed-in browser state and actual cover results unverified.

## 14 December 2026 · Duplicate titles
f423387 GitHub Pages deployment succeeded. Group recognised Murakami variants under one dropdown and Recent Reads title. Preserve separate saved sessions through Current bank and Earlier bank controls. Correct Butter, Convenience Store Woman and Gorillaz: Rise of the Ogre including the stray Then tap C suffix. Node simulated DOM checks passed for duplicate variants, both sessions, recent list and corrected names. Signed-in library not inspected.

## 14 December 2026 · Single selector
ad40c51 Pages deployment succeeded. Keep the novel dropdown and remove Current bank and Earlier bank controls. Select the canonical entry on refresh, retaining older data without exposing separate versions. Node simulated DOM test passed for selection, deduplication and history retention. Signed-in view unverified.

## 14 December 2026 · Reading resources
5c90bd1 Pages deployment successful. Prompt synopses now 150–200 words. Published title Colorless Tsukuru Tazaki and His Years of Pilgrimage. Show 158-word summary when missing or above 200 words for this book, supplement fewer than five eligible quotes from eight checked passages, show four cover candidates immediately and retry recent thumbnail failures. Saved resources remain intact. Node simulated DOM checks passed. Publisher and Vulkan images opened directly, two other photo links unconfirmed. Signed-in display unverified.

## 14 December 2026 · Reading format and gallery
4fc7ffb Pages deployment succeeded. Make prompt requires four story-arc sections around 50 words each, including ending. Murakami fallback 51/51/48/46. Show five terms and five valid quotations, preserve existing data, require exactly five of each supplied resource on import. Two Gorillaz covers and four international Murakami covers with recent thumbnail retries. Remove repeated slots. Other books use image checks and visual matching where CORS allows. Simulated DOM tests passed for counts, gallery tiles and import. Six source images opened independently. Signed-in browser not verified. Existing unrelated book synopses unchanged.


## 14 December 2026 · JSON import recovery
7895c15 committed and source readback verified. Both import handlers use bounded recovery for BOM, fenced JSON, HTML entities and escaped JSON. Existing validators, confirmation and persistence unchanged. Ten synthetic parsing cases and five rejection cases passed; valid JSON preserved exactly. Editorial limitation: malformed entity-encoded text may decode intentional entity literals. Actual Alchemist payload, signed-in import and live deployment not yet verified.
