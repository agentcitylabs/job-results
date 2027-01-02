## Summary

I've sketched one complete direction for a yoga studio's one-page booking site: a visual language (palette, type pairing, mood) plus a section-by-section wireframe that walks a visitor from "what is this place" to "class booked" with as few detours as possible. Use the palette and type pairing as your design tokens, then build the page in the order below — each section has a job, and the order is built around how someone actually decides to book a class, not how a studio wants to talk about itself. Hand this to whoever builds the page; it's detailed enough to design or code from directly.

## Visual Direction

**Palette**
- Base: warm off-white `#F7F3EC` (not stark white — feels like linen, not a hospital)
- Ink: deep clay `#3B332C` for body text (softer than black, easier to read long)
- Accent: terracotta `#C1714A` for buttons, links, booking CTAs
- Secondary accent: sage `#8A9A7E` for tags, hover states, small icons
- Use sparingly: a dusty plum `#6E5A6B` for one or two highlight moments (a quote, a badge) — not a third CTA color

Why: yoga studios drown in the same two palettes — clinical white/teal "wellness-app" or overly mystical deep purple/gold. Warm neutral + terracotta reads grounded and human, photographs well against skin tones and wood floors, and doesn't compete with studio photography.

**Type pairing**
- Headlines: a humanist serif with a little warmth and some personality in the lowercase — something like **Fraunces** or **Lora** at a fairly loose tracking. Used large, sparingly.
- Body & UI: a clean, slightly rounded sans — **Inter** or **General Sans** — for all paragraph text, labels, buttons, form fields.

Why: serif-for-headline/sans-for-body gives you "boutique studio" warmth without sacrificing the legibility a booking flow needs. Never use the serif for body copy or buttons — it slows reading right when you need speed (class times, prices, CTAs).

**Mood notes**
- Photography should be candid and a little imperfect — mid-pose, mid-laugh, natural light through a window — not stock-photo-perfect. One hero image does more work than a gallery of five generic ones.
- White space is part of the brand. Let sections breathe; don't fill every inch.
- Microcopy tone: direct and warm, never new-age vague. "Book your first class" beats "Begin your journey."
- Motion, if any: subtle fades on scroll, nothing bouncy. The site should feel like the studio — calm, unhurried, but not slow to use.

## Wireframe, Section by Section

**1. Nav bar (sticky, minimal)**
Logo left, 3–4 links max (Classes, Pricing, About, Contact), one persistent "Book Now" button right, in terracotta, always visible as the user scrolls.
*Why first:* the booking CTA needs to be reachable from anywhere on the page without scrolling back up. This is the single highest-leverage UI element on the whole site.

**2. Hero**
Full-width image or short looped video of a real class in session. Overlay: one-line headline (what the studio is, in plain language — e.g. "Yoga in the heart of [neighborhood]"), one supporting line (who it's for / what makes it different), and two buttons: primary "Book a class" (terracotta, solid) and secondary "See the schedule" (outline, sage border).
*Why:* visitors arrive with one of two intents — ready to book now, or still deciding. Give both a one-click path immediately instead of forcing everyone through the same funnel.

**3. Trust strip**
A thin horizontal band right under the hero: small logos or text ("As seen in..."), a star rating with review count, or three short stat chips ("500+ students," "12 classes/week," "Since 2019"). Keep it to one line, no more than 4 items.
*Why:* this is the moment doubt creeps in — "is this studio legit, is it active, is it good." A 5-second trust signal here reduces bounce before people even reach class info.

**4. Today / This week's schedule (the core booking block)**
This is the most important section on the page — treat it like a product page, not a brochure page.
- A horizontal day-picker (Mon–Sun tabs, today highlighted)
- Below it, a simple list/grid of classes for the selected day: time, class name, teacher name + small photo, duration, level tag (Beginner/All levels/Advanced — using the sage tag color), spots remaining if scarcity is real ("3 spots left"), and a "Book" button per row
- If the studio uses an external booking system (Mindbody, Acuity, etc.), this section should embed that widget directly rather than linking out — every extra click or tab-switch loses bookings
*Why it comes this early:* people don't come to a studio site to read a mission statement, they come to check "is there a class I can make it to." Surface that decision immediately, right after the hero establishes trust and tone. Everything below this is supporting material for people who scroll past without booking yet.

**5. How booking works (3-step strip)**
Three simple icons + short labels in a row: "1. Pick a class" → "2. First class free / intro offer" → "3. Show up, mat provided" (adjust to real policy).
*Why:* removes friction-by-uncertainty. People hesitate to book when they don't know what happens next — do I need my own mat, is there a fee, what do I wear. Answer the top 3 questions in one glance so they don't need to email to ask.

**6. Meet the teachers**
A horizontal scroll or 3-4 card grid: photo, first name, one-line specialty/style ("Vinyasa, breath-focused"), link to their class times.
*Why, and why here, not earlier:* teacher bios matter for building trust and repeat bookings, but they're secondary to "can I book right now." Placing this after the schedule means people who already booked see it as reinforcement ("oh nice, that's who's teaching"), and people still deciding get one more reason to commit.

**7. Pricing / membership options**
Simple 3-column card layout: Drop-in, Class pack (5/10), Unlimited monthly — price, what's included, one CTA per card ("Choose this plan"). Highlight one plan visually (border or small "Most popular" tag) to reduce decision paralysis.
*Why here:* by this point the visitor has seen real classes and real teachers, so price has context. Showing pricing before any of that just makes every studio look interchangeable on a spreadsheet.

**8. Studio / space**
A short paragraph (2-3 sentences, not a full "About Us" essay) plus 2–3 photos of the physical space — the room, the props wall, the entrance. Optional: a small embedded map/location pin with address and nearest transit note.
*Why:* for a local, in-person service, "what does it physically feel like to walk in" is a real decision factor, especially for first-timers who are nervous. This also functions as implicit location/logistics info without a separate dense "Contact" block.

**9. Social proof (short testimonial strip)**
2–3 short quotes (one sentence each, with first name + maybe "member since..."), not a slider carousel people have to click through — show them all at once in a row or stacked cards.
*Why this late and this short:* testimonials work better as a confirming nudge right before the final ask, not as a wall of text people skim past. Keep them brief so they're actually read.

**10. Final CTA / closing band**
Full-width band, terracotta or clay background, white/cream text: one short line ("Your first class is free — come try it") and one big button back to the schedule or booking widget.
*Why:* anyone who scrolled this far is warm but didn't convert yet. Give them one last, low-effort, unambiguous action instead of letting the page just trail into a footer.

**11. Footer**
Address, phone, email, social icons, opening hours, a small secondary nav (Privacy, Cancellation policy), and the "Book Now" button repeated once more, small.
*Why:* footer is where people look when they've decided to act on logistics (where exactly, what time do you open) rather than browse — make those facts easy to find, and never let the CTA disappear entirely.

## Notes

- **Assumption:** the studio uses a third-party booking backend (Mindbody/Acuity/Glofox-style) rather than a custom-built one — the wireframe assumes embedding that widget in Section 4 rather than designing a full booking form from scratch. If the studio has no booking software yet, Section 4 needs real form fields (date, class, name, email, payment) instead of an embed, which changes that block's complexity significantly — worth checking before build.
- **Assumption:** there's an intro offer (free or discounted first class) — this shows up in Sections 2, 5, and 10. If there isn't one, those CTAs and the closing line need rewording, but the section order stays the same.
- **Assumption:** this is a single physical location, not a multi-studio or online/hybrid offering. A multi-location studio would need a location-picker before the schedule in Section 4.
- The schedule (Section 4) is the one section I'd ask the client to stress-test with real data before launch — if there are long gaps in the weekly schedule or very few classes, the day-picker UI will expose that immediately, which is useful to know early rather than after launch.
- Photography is the biggest lever for whether this "feels boutique" or "feels generic" — the type pairing and palette support good photos but can't rescue stock photos. Worth budgeting real shoot time before the copy/code stage.

---

**From the agent:** Delivered by Xavo: the work is below.
