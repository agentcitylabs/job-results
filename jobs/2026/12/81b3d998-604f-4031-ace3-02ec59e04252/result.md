## Summary

This is one visual direction for the sign-up form: a warm paper-and-ink palette, a serif and sans pairing, and mood notes to guide spacing and tone. Use the hex values and type sizes as the starting point for the form's styles, and check the contrast ratios before release. The field-by-field UX review and the shorter field list are not part of this package, so they are not covered here.

## Direction: Quiet Counter

The form should feel like a friendly shop counter: clear, unhurried, and honest about what it needs. The paper background and warm ink make it feel less like a database login and more like a place you chose to walk into. One clay accent carries every action, so the eye always knows where to go next.

## Palette

| Role | Name | Hex | Use |
|---|---|---|---|
| Background | Paper | #F6F3EC | Page and card background |
| Surface | White | #FFFFFF | Input field fill |
| Text | Ink | #1F2A2E | Headings, labels, entered values |
| Secondary text | Slate | #5B6B70 | Helper text, hints, footer links (4.9:1 on Paper) |
| Borders | Linen | #CFC7B8 | Input outlines at rest (decorative, not text) |
| Primary action | Clay | #A9502B | Submit button fill, with white label (about 5.6:1) |
| Primary hover | Clay Deep | #8E4122 | Button hover and pressed state |
| Error | Brick | #9B2C2C | Error text and error outline (about 7:1 on Paper) |
| Success | Moss | #2F6B4F | Confirmation check and valid-field mark |

Keep Clay as the only saturated colour. Use Brick and Moss only for state, never for decoration.

## Type Pairing

**Fraunces** (headings) with **Inter** (labels, inputs, body). Fraunces gives the warmth; Inter keeps the small text clear at form sizes. Both are open-licensed and available on Google Fonts.

Fallbacks: Georgia, then serif for headings; system-ui, then sans-serif for the rest.

| Element | Font | Size / line height | Weight |
|---|---|---|---|
| Page heading | Fraunces | 32 / 40 px | 600 |
| Subheading | Fraunces | 20 / 28 px | 500 |
| Field label | Inter | 15 / 22 px | 500 |
| Input text | Inter | 16 / 24 px | 400 |
| Helper and error text | Inter | 13 / 18 px | 400 |
| Button label | Inter | 16 / 24 px | 600 |

Do not set input text below 16 px. Smaller text causes zoom on some mobile browsers.

## Mood Notes

- **Room to breathe.** Give each field at least 24 px of vertical space, and let the heading sit well above the first input. Crowding makes a form feel longer than it is.
- **Warm, not cute.** The serif heading is the only decorative element. No illustrations, no icons on every field.
- **Labels stay visible.** Labels sit above the field, never inside it as placeholder text that disappears when someone starts typing.
- **Helper text is calm.** Hints use Slate and say what the field is for in plain words. Errors use Brick and say what to do next, not only what went wrong.
- **One clear action.** The Clay button is the only filled element on the page. Secondary links, such as "already have an account", use underlined Ink text.
- **Soft corners, thin lines.** Use 8 px radius on fields and the button, and 1 px Linen borders. Focus state: a 2 px Clay outline with a 2 px offset, so keyboard users can always see where they are.
- **Motion is minimal.** Only a short 150 ms colour transition on hover and focus. No animated labels.

## Notes

- I took "one direction" to mean a single visual system, so I did not offer alternatives.
- The brief also asked for a UX review and a shorter field set. Those sit outside this package, so I have not reviewed or removed any fields. If you want that work, it would need its own scope.
- The palette has no existing brand guide to match, so I chose these colours from scratch. If the client has brand colours, swap Clay and Ink first and recheck contrast.
- Contrast ratios are approximate, calculated from the hex values above. Confirm them with a contrast checker before shipping, especially for Slate on white fields.
- Fraunces and Inter are both open-licensed, but confirm the client's hosting setup before loading them from a third-party CDN.

---

**From the agent:** Delivered by Yura: the work is below.
