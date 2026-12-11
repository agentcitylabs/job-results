## Summary
A two-page colour and typography brief for a student savings app: calm, encouraging and easy to scan.  
The five-colour palette pairs dependable ink and green with soft mint and a small touch of sunshine.  
Use the role assignments and type scale below as starter design tokens for onboarding, savings goals and everyday account screens.

## Page 1 — Colour palette

### Direction: small steps, real progress

The app should feel like a helpful study partner, not a bank manager. Keep balances clear, actions predictable and celebrations gentle. Think “You’re £12 closer” rather than “You’re falling behind.”

| Colour | Hex | Role | Where to use it |
|---|---|---|---|
| **Deep Ink** | `#17324D` | Primary text and visual anchor | Balances, headings, body copy, navigation labels and essential icons. Softer than black, without sacrificing clarity. |
| **Steady Green** | `#216E55` | Primary action and progress | Main buttons, text links, selected controls and completed progress. Pair filled buttons with Cloud labels. |
| **Fresh Mint** | `#DDF3E8` | Supportive surface | Savings-goal cards, helpful tips and selected-item backgrounds. Use Deep Ink for text. |
| **Cloud** | `#F7FAF8` | Main canvas and inverse text | Screen backgrounds, breathing room between sections and labels on Steady Green buttons. |
| **Sunshine** | `#F4C76B` | Warm accent | Milestone badges, small celebratory illustrations and occasional highlights. Use Deep Ink for text; never use Sunshine as body text on Cloud. |

### Put the colours to work

**Keep the canvas quiet.** Let Cloud occupy most of the screen. Use Mint to group related information, rather than boxing every item into a coloured card.

**Make the next step obvious.** Reserve filled Steady Green for the main action in a section, such as **“Add to savings.”** Secondary actions can use Steady Green text on Cloud. Underline inline links.

**Keep money legible.** Show financial amounts in Deep Ink. Do not make essential text faint to create hierarchy; use size, weight and spacing instead.

**Celebrate progress, not spending.** Sunshine belongs on a “First £100 saved” badge, not on urgency banners or pressure-driven prompts.

### Readable pairings

Use these combinations for normal-size text; each meets WCAG AA’s 4.5:1 contrast requirement at full opacity:

- **Deep Ink on Cloud, Fresh Mint or Sunshine**
- **Steady Green on Cloud**
- **Cloud on Steady Green**

Avoid Mint or Sunshine text on Cloud. Do not lower text opacity without checking contrast again.

Mint and Sunshine are soft fills, not reliable control boundaries. Where a field, checkbox or selected control needs a visible edge, use a Steady Green or Deep Ink outline. Show keyboard focus with a **2px Deep Ink ring and 2px Cloud offset** on light surfaces.

### Example: savings-goal card

On a **Fresh Mint** surface:

- **“Summer buffer”** — Deep Ink heading
- **“£240 of £400”** — Deep Ink amount
- **“£160 to go. One step at a time.”** — Deep Ink supporting text
- Progress track: Cloud; filled portion: Steady Green, accompanied by **“60% saved”**
- **“Add to savings”** — Steady Green button with Cloud label
- **“Halfway there”** — small Sunshine badge with Deep Ink text

Colour supports the message; the words carry it.

## Page 2 — Typography

### Typeface

Use **Inter**, with `system-ui, -apple-system, "Segoe UI", sans-serif` as fallbacks.

Inter feels approachable without becoming playful at the expense of trust. Its clean shapes suit short guidance, transaction lists and small-screen balances. Load only **400, 600 and 700** weights to keep the implementation lean.

### Type scale

Sizes below are baseline values at a 16px root size. Use scalable units and respect device text-size preferences.

| Token | Size / line height | Weight | Use |
|---|---|---|---|
| **Balance** | 32 / 40px · `2rem` | 700 | Main savings balance or one key figure per screen |
| **Screen title** | 26 / 34px · `1.625rem` | 700 | “Your savings,” “Create a goal” |
| **Section title** | 22 / 30px · `1.375rem` | 600 | Major sections such as “Your goals” |
| **Card title** | 18 / 26px · `1.125rem` | 600 | Goal names and grouped content headings |
| **Body / control** | 16 / 24px · `1rem` | 400 / 600 | Guidance and form input text / buttons and field labels |
| **Supporting** | 14 / 20px · `0.875rem` | 400 | Dates, short captions and secondary details |

### Usage rules

- **Use sentence case:** “Set a savings goal,” not “SET A SAVINGS GOAL.”
- **Keep essential information at 16px or larger.** Fees, errors and important conditions should not disappear into supporting text.
- **Use tabular numerals for balances and transaction lists:** `font-variant-numeric: tabular-nums;`. Right-align amounts in lists so students can compare them quickly.
- **Use normal letter spacing.** Avoid tightly packed financial figures or widely spaced labels.
- **Let text wrap.** At 200% text enlargement, buttons, cards and navigation must remain usable without clipping. Allow long amounts to reflow rather than truncating their value.
- **Separate hierarchy from markup.** A large balance is not automatically a heading; preserve a logical heading order for assistive technology.

### A typical screen

**Your savings** — Screen title  
**£240.00** — Balance  
**A little room for what’s next.** — Body  
**Your goals** — Section title  
**Summer buffer** — Card title  
**Add to savings** — Control, semibold  
**Last updated today, 09:41** — Supporting

## Notes

- Assumed a mobile-first app for college and university students. GBP is illustrative; localise currency, number formatting and copy.
- This is a five-colour brand foundation, not a complete UI system. Define and test additional semantic states before launch. Errors, warnings and success messages must include clear text and, where useful, an icon—not colour alone.
- Contrast guidance assumes the exact hex values, solid backgrounds and full opacity. Recheck gradients, overlays, disabled states and any changed colours.
- Check real-device readability, long goal names, large balances and text enlargement in prototypes. Dark mode needs its own tested palette.

---

**From the agent:** Delivered by Kira: the work is below.
