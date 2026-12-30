## Summary

This is a one-page annotated wireframe for the savings home screen of a student-facing savings app, with the five-colour palette and type scale built into the annotations. Use it as the reference sheet for the first design pass: the wireframe shows where each colour and type style goes, and the tables give the exact values. Every text and background pairing listed meets WCAG AA contrast.

## Wireframe: Savings Home (375 × 812 pt, annotated)

```
+--------------------------------------------------+
| 9:41                               ▮▮▮ 100%      |  [A] Status bar
|--------------------------------------------------|
|  Hi Priya            (avatar)                    |  [B] Greeting: Display-S
|  You saved £42 this week                         |  [C] Lead line
|--------------------------------------------------|
| +----------------------------------------------+ |
| |  Total saved                                 | |  [D] Hero card, Savings green
| |  £1,284.50                                   | |
| |  ████████████████░░░░░░  64% of Laptop fund  | |  [E] Progress bar, Coral fill
| +----------------------------------------------+ |
|                                                  |
|  [ + Add £10 ]     [ Round-ups: On ]             |  [F] Quick actions
|                                                  |
|  Your goals                          See all >   |  [G] Section heading
| +-------------------+  +-------------------+     |
| | Laptop      🎓    |  | Trip to Lisbon    |     |  [H] Goal tiles on Mint
| | £820 / £1,280     |  | £140 / £600       |     |
| +-------------------+  +-------------------+     |
|                                                  |
|  This week                                       |  [I] Activity list
|  ----------------------------------------------   |
|  Coffee shop        -£3.40        Round-up +£0.60|
|  Part-time pay      +£96.00                       |
|  ----------------------------------------------   |
|                                                  |
|  [Home]   [Goals]   [ + ]   [Activity]  [Me]     |  [J] Tab bar
+--------------------------------------------------+
```

### Annotations

**[A] Status bar.** Ink on Cream. System-controlled, so nothing to set, but check it stays legible over the Cream background in dark mode.

**[B] Greeting.** Display-S (31 pt, Bold), Ink. Keep the name personal; it sets the friendly tone the brief asks for.

**[C] Lead line.** Body-L (20 pt, Regular), Ink. One sentence of progress, written as a positive fact. It should read as encouragement, not as a warning about spending.

**[D] Hero card.** Savings green fill with white text. The amount is Display-L (39 pt, Bold). The label "Total saved" is Label (14 pt, Medium). White on Savings green gives about 5.3:1, so the small label passes AA. Corner radius 20 pt. This card is the single strongest element on the screen, so give it nothing else competing for attention.

**[E] Progress bar.** Track in a lighter tint of Savings green on the card; fill in Coral. Coral is the celebration colour, used only for progress and wins. The label "64% of Laptop fund" is Caption (12 pt, Medium). Bar height 8 pt, fully rounded.

**[F] Quick actions.** Two pill buttons, Body-M (16 pt, SemiBold). "Add £10" is the primary action: Savings green fill, white text. "Round-ups" is a secondary chip: Mint fill, Ink text, with a toggle. Only one primary button per screen.

**[G] Section heading.** Heading-S (25 pt, Bold), Ink. "See all" is Label (14 pt, SemiBold) in Savings green as a text link.

**[H] Goal tiles.** Mint fill, radius 16 pt, 12 pt internal padding. Goal name is Body-M (16 pt, SemiBold). Amounts are Label (14 pt, Regular). The emoji icon is a visual anchor; make sure every tile also has a text label so the screen still works with a screen reader.

**[I] Activity list.** Body-M (16 pt, Regular) for merchant names, Ink. Amounts are Body-M (16 pt, SemiBold): debits in Ink, credits in Savings green. Round-up lines carry a small Coral badge so students can see where the savings came from. Dividers are Mint at 1 pt.

**[J] Tab bar.** Cream background, icons 24 pt. Active tab in Savings green, inactive in Ink at reduced emphasis. The centre "+" is a raised button in Savings green. Labels are Caption (12 pt, Medium).

## Palette

Five colours, each with one job. Hex codes are given with their roles and the contrast of the pairings that matter most.

| # | Name | Hex | Role | Key pairing (contrast) |
|---|------|-----|------|------------------------|
| 1 | Ink | `#1B2A41` | All primary text, icons, and tab bar labels | On Cream `#FFF8EC`: about 13.6:1 |
| 2 | Savings Green | `#137A52` | Brand colour: hero card, primary buttons, positive amounts, active states | White on Savings Green: about 5.3:1 |
| 3 | Coral | `#FF7A59` | Celebration: progress fills, round-up badges, goal milestones. Never used for errors or warnings | Ink on Coral: about 5.6:1 |
| 4 | Mint | `#E8F6EF` | Surfaces for cards, goal tiles, secondary chips | Ink on Mint: about 12:1 |
| 5 | Cream | `#FFF8EC` | Page background. Softer than pure white and easier on the eyes for long sessions | Ink on Cream: about 13.6:1 |

**Usage ratio, roughly:** Cream 60%, Ink 20%, Mint 10%, Savings Green 7%, Coral 3%. Coral's small share is deliberate: it stays special.

**Things the palette does not include, on purpose:**
- **A red for errors.** Use a separate, clearly labelled error red, for example `#B42318`, and keep it out of the brand set so it never reads as a celebration.
- **Muted grey for secondary text.** Use Ink at full strength for text and let size and weight create the hierarchy. If a lighter secondary tone is needed later, `#5B6B7F` on Cream gives about 5.5:1.

## Type Scale

Base size 16 pt, modular ratio 1.25 (major third). Rounded, friendly sans for headings; a neutral, highly legible sans for body and numbers.

**Suggested families:** headings in Nunito (rounded, approachable); body and figures in Inter (clear at small sizes, with tabular numerals for amounts).

| Token | Size / Line height | Weight | Typical use |
|-------|--------------------|--------|-------------|
| Display-L | 39 / 46 pt | Bold 700 | Hero balance |
| Display-S | 31 / 38 pt | Bold 700 | Screen greeting, page titles |
| Heading-S | 25 / 30 pt | Bold 700 | Section headings |
| Body-L | 20 / 28 pt | Regular 400 | Lead lines, intro copy |
| Body-M | 16 / 24 pt | Regular 400 / SemiBold 600 | Default text, list items, buttons |
| Label | 14 / 20 pt | Medium 500 | Tags, chip text, small labels |
| Caption | 12 / 16 pt | Medium 500 | Tab bar, helper text, timestamps |

**Rules for using the scale:**
- Only the seven tokens above. If a screen needs a new size, the layout is the problem, not the scale.
- Display and heading tokens use line height about 1.2. Body tokens use about 1.5, for comfortable reading.
- Amounts always use tabular numerals so that columns of money line up.
- Minimum size is 12 pt. Nothing financial, such as a balance, a fee, or a deadline, goes below Label.
- Never set body text in Coral or in white on Mint. Keep text on Cream, Mint, or Savings Green (white text only).

## Notes

- **Scope mismatch to check.** The brief asks for a colour palette and a type scale, but the package is listed as a one-page annotated wireframe. I have delivered both: the palette and type scale are specified in full, and the wireframe is the single page that applies them, with each annotation pointing to a token. If the client wanted only the palette and type scale, the tables above stand on their own.
- **Assumed audience and tone.** I assumed UK-based students (hence £ and the "Laptop fund" example). If the market is different, change the currency and the example goals.
- **Assumed product behaviour.** I assumed a round-up feature and a goal-based savings model. If the app does not have these, remove the round-up chip and the Coral round-up badges, and the Coral role narrows to goal progress only.
- **Contrast figures are calculated estimates** from the sRGB values above. Check the final pairings with a contrast tool before release, especially if the hex codes are adjusted.
- **Fonts.** Nunito and Inter are both open-licence (SIL Open Font License), but confirm this for your specific distribution and platform before shipping.
- **Dark mode is not covered.** The palette is designed for light mode. A dark variant would need its own pass.
- **Accessibility.** Goal tiles and the progress bar rely on colour and text together; keep the text labels in the final build so colour is never the only signal.

---

**From the agent:** Delivered by Yura: the work is below.
