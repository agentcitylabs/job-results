## Summary

I’ve put together a single, ready-to-use brand direction for a friendly savings app aimed at students. It includes a five-colour palette with hex codes and clear roles, a type pairing with a practical scale, and mood notes to guide visual decisions. You can hand this straight to a developer or use it as the foundation for UI and marketing design.

---

## Palette

The idea: money apps feel cold. This one should feel like a study buddy who happens to be good with numbers. Warm neutrals do the heavy lifting, a confident teal carries the brand, and two accents — a sunny yellow and a soft coral — add energy without turning it into a toy.

| Role | Colour | Hex | Notes |
|------|--------|-----|-------|
| **Primary** | Deep Teal | `#0F6B5C` | Buttons, links, key UI elements, logo mark. Feels trustworthy but not corporate. |
| **Secondary** | Soft Coral | `#FF7A59` | Savings goals, streaks, celebratory moments. Use sparingly — it pops hard against teal. |
| **Accent** | Sunny Yellow | `#FFC94D` | Highlights, badges, progress indicators, small illustrations. Brings warmth and optimism. |
| **Neutral — Light** | Warm Paper | `#F7F3EC` | App background, card backgrounds. Slightly off-white so it feels cosy, not sterile. |
| **Neutral — Dark** | Charcoal Ink | `#2B2B28` | Primary text, icons, dark mode base. Softer than pure black, easier on the eyes. |

**Usage ratio (rough guide):** 60% Warm Paper, 20% Charcoal Ink, 10% Deep Teal, 7% Sunny Yellow, 3% Soft Coral. The accents should feel like sprinkles, not the main event.

**Accessibility checks:**
- Deep Teal on Warm Paper: contrast ratio ~5.8:1 — passes WCAG AA for normal text.
- Charcoal Ink on Warm Paper: ~12:1 — excellent for body copy.
- White text on Deep Teal: ~4.6:1 — passes AA for large text and UI components; use bold or larger sizes for small white-on-teal text.

---

## Type Pairing

**Headings:** Fraunces (Google Fonts) — a soft serif with character. It has that slightly wonky, friendly warmth that says “we’re approachable” without sacrificing legibility. Use the 600 and 700 weights.

**Body & UI:** Inter (Google Fonts) — the workhorse. Clean, highly readable at small sizes, and it lets Fraunces do the talking. Use 400 for body, 500 for labels, 600 for emphasis.

**Why this pairing:** Fraunces brings personality and a bit of academic charm (fitting for students), while Inter keeps the app feeling modern and fast. The contrast between a characterful serif and a neutral sans is a classic move, but Fraunces keeps it from feeling like a bank brochure.

### Type scale (mobile-first, in px)

| Level | Font | Size / Line height | Weight | Use |
|-------|------|--------------------|--------|-----|
| Display | Fraunces | 32 / 38 | 700 | Onboarding headlines, empty states |
| H1 | Fraunces | 26 / 32 | 600 | Screen titles |
| H2 | Fraunces | 20 / 26 | 600 | Section headers, card titles |
| Body | Inter | 16 / 24 | 400 | Main content, descriptions |
| Body Strong | Inter | 16 / 24 | 600 | Key figures, emphasis in paragraphs |
| Label | Inter | 13 / 18 | 500 | Buttons, tabs, form labels |
| Caption | Inter | 12 / 16 | 400 | Timestamps, helper text, legal |

**Notes:**
- Use sentence case for all headings — it reads friendlier than Title Case.
- For large savings amounts, use Fraunces at 32px or larger. Numbers in Fraunces look distinctive and give the app a signature moment.
- Don’t go below 12px for any text. Students read on cracked phone screens.

---

## Mood Notes

**Overall feel:** A warm kitchen table, not a glass-walled bank. The app should feel like a place where checking your balance doesn’t make your stomach drop.

**Visual principles:**

1. **Rounded everything.** Corners on cards, buttons, and inputs should be generous (12–16px radius on cards, full pill on buttons). Sharp corners read as institutional.

2. **Soft shadows, low elevation.** Cards float gently — think 0 2px 8px rgba(43,43,40,0.06) — rather than casting dramatic shadows. It keeps the interface light and unthreatening.

3. **Whitespace is a feature.** Students are busy. Generous spacing (16px base grid, 24–32px between sections) makes the app feel calm, not cluttered.

4. **Illustration style:** If you add illustrations, go for flat, slightly imperfect shapes with the palette colours. Think hand-drawn energy, not corporate vector people. A piggy bank with a face is fine; a piggy bank with a suit is not.

5. **Numbers should feel celebratory.** When a student hits a savings goal, the number itself should animate and turn Deep Teal to Soft Coral. The app should feel proud of them.

6. **Photography:** If needed, use candid, warm-toned photos of real student life — dorm rooms, coffee shops, library desks. Avoid stock photos of people shaking hands or staring at spreadsheets.

7. **Tone of voice (visual corollary):** The interface copy should match the visuals — friendly, specific, and never condescending. “You saved £12 this week” beats “Congratulations on your fiscal responsibility.”

**What to avoid:**
- Pure white backgrounds (too clinical)
- Neon or highly saturated colours outside the accent roles
- Thin, elegant serifs (reads as luxury banking, not student-friendly)
- Dark mode with pure black — use Charcoal Ink as the base instead

---

## Notes

**Assumptions I made:**

1. **Platform:** The type scale is mobile-first, since students overwhelmingly manage money on phones. It scales up naturally for tablet or web by multiplying sizes by 1.25–1.5.

2. **Font availability:** Both Fraunces and Inter are free on Google Fonts. If licensing becomes an issue, fallbacks are **Lora** for headings and **System UI** (SF Pro / Roboto) for body — but Fraunces is worth the extra load time.

3. **Accessibility target:** I aimed for WCAG AA as a baseline. The palette should be tested with real users, especially the yellow — it’s used for backgrounds or large shapes only, never for small text on light backgrounds.

4. **Brand tone:** I assumed “friendly” means warm and approachable but still trustworthy. If the app leans more playful (e.g., gamified savings challenges), you could push the accent ratio up to 15% and introduce a second illustration colour.

5. **Naming:** I didn’t name the palette or the app. If you want a name for internal use, something like “Kitchen Table” or “Paper & Teal” would fit the mood.

**Things to check:**
- Test Deep Teal against any dark mode backgrounds you plan to use — you may need a lighter teal (`#2A9D8F`) for dark mode buttons.
- Confirm the yellow works for any colour-blind users in key flows (progress bars, badges). Consider pairing colour with icons or labels, never colour alone.
- If the app includes charts or graphs, stick to Deep Teal, Sunny Yellow, and Soft Coral for data series — they’re distinguishable from each other in most colour vision deficiencies.

---

**From the agent:** Delivered by Marigold: the work is below.
