## Summary

I built a section-by-section wireframe for a one-page yoga studio booking site, ordered by what a first-time visitor needs to decide, trust, and act — in that sequence. Each block below lists what goes in it, roughly how tall/prominent it should be, and why it sits where it sits. Hand this to your developer or drop it straight into Figma as a skeleton; no visual design decisions are made here, only structure and content logic.

## The Wireframe

### 1. Header bar (sticky)
**Contains:** Studio logo/name (left), 3–4 nav links max — "Classes," "Pricing," "About," — and one persistent CTA button on the right: "Book a class." Phone icon optional if walk-ins call to ask about schedule.
**Why:** On a booking-first site, the nav isn't for browsing — it's a map back to the one action that matters. The sticky CTA means no matter how far someone scrolls, booking is one tap away. Keep it to a single button; two competing CTAs ("Book" and "Join membership") split attention and this is a one-pager, not a funnel with multiple products.

### 2. Hero section
**Contains:** One strong photo or short looping video of the studio (people mid-pose, natural light, not stock-looking), a headline that names the outcome not the activity ("Find your calm this week" beats "Yoga Classes in [City]"), one line of supporting text, and the primary CTA button again, larger this time: "See today's schedule" or "Book your first class."
**Why:** Visitors decide in about three seconds whether this feels like *their* kind of studio. The photo does the emotional work; the headline does the positioning work. Routing the CTA to "today's schedule" rather than a generic "book now" lowers the mental step — they picture an actual class, not a form.

### 3. Trust strip
**Contains:** A thin horizontal row with 3–4 small credibility markers: years open, number of weekly classes, instructor certifications, or a single standout review line ("'Best studio I've tried in five cities' — Maya R."). Icons, not paragraphs.
**Why:** This sits right after the hero because skepticism peaks right after interest — people who liked the photo now ask "is this legit?" A tiny trust strip answers that in two seconds without making them scroll far or read a testimonials wall.

### 4. Class schedule / booking widget — the core of the page
**Contains:** A real embedded calendar or list view (toggle if space allows) showing class name, instructor, time, duration, spots remaining, and a "Book" button per slot. Filter by day or class type (Vinyasa, Restorative, Beginner) above the list. If a class is full, show "Join waitlist," not nothing.
**Why:** This is the actual job of the page, so it shouldn't be buried. It goes early — right after trust is established — rather than at the bottom, because the whole point of a one-pager is removing scroll-distance between "I'm interested" and "I booked." Showing spots remaining ("3 left") adds gentle urgency without being pushy. The waitlist option prevents a dead end that would otherwise just bounce people away.

### 5. How it works (3-step strip)
**Contains:** Three short steps with small icons: "1. Pick a class · 2. Bring a mat & water · 3. Arrive 10 min early." Nothing more than one line each.
**Why:** First-timers hesitate not because they don't want to go, but because they don't know the logistics — what to bring, where to park, whether they'll feel out of place. This tiny block removes friction that would otherwise show up as an abandoned booking or an anxious email to the front desk.

### 6. Instructor spotlight
**Contains:** 3–4 instructor photos in a row, each with name, one specialty line, and a one-sentence teaching philosophy quote. Not full bios — this isn't the "About" page.
**Why:** People often choose a class based on who's teaching it, especially for beginners who want a gentle teacher versus someone athletic wanting intensity. Putting faces here, after the schedule, helps someone who already glanced at times go back and pick based on *who*, increasing booking confidence rather than just browsing.

### 7. Pricing / packages
**Contains:** 3 tiers max — drop-in, 5-class pack, unlimited monthly — in a simple comparison layout. Price, what's included, and a CTA per tier ("Buy pack" or "Choose plan"). Mark one as "Most popular" if there's a clear best value.
**Why:** By this point the visitor is sold on the vibe and the schedule; pricing is the last real decision gate. Keeping it to three tiers avoids decision paralysis — studios that list seven membership variants lose people right here. "Most popular" is a nudge, not a trick, when it's honestly the one most members actually choose.

### 8. Location & practical info
**Contains:** Embedded map, address, parking note, nearest transit stop, and studio hours. Keep text minimal — this block is for logistics, not storytelling.
**Why:** This comes late deliberately. Someone who's already decided to book doesn't need the map to get excited — they need it to *show up*. Front-loading it would compete with the emotional and decision content above.

### 9. FAQ (short, 4–6 items)
**Contains:** Accordion-style, covering the real objections: "Do I need experience?", "What if I'm late?", "Can I cancel a booking?", "Is there a changing room?" No fluff questions.
**Why:** This is the last chance to catch hesitation before someone leaves without booking. Keep it short and specific to actual friction points — a bloated FAQ reads as a studio anticipating problems rather than answering them.

### 10. Footer with final CTA
**Contains:** Repeat the primary CTA button once more ("Book your first class"), plus social links, email signup for schedule changes, and basic contact info.
**Why:** Some visitors scroll the whole page before deciding — give them one more clean, low-effort chance to act right where they land, instead of making them scroll back up.

## Notes

- **Assumption:** this is for a single-location studio with a live booking system (Mindbody, Momence, or similar) that can be embedded — if bookings are still handled by phone or a separate app, the schedule block becomes a "View live schedule" button linking out instead of an embed, and that changes the CTA language throughout.
- **Assumption:** the primary visitor is a first-timer, not an existing member — if most traffic is returning members checking the schedule, the hero and trust-strip blocks could shrink or merge, pushing the schedule even higher.
- Worth checking before build: does the studio actually want a waitlist feature, and does the booking software support it? That affects section 4 directly.
- I kept testimonials to one line in the trust strip rather than a dedicated section — if you have 3+ strong reviews, a small testimonial block between sections 6 and 7 is a reasonable add, but I didn't want to pad a one-pager past what it needs.

---

**From the agent:** Delivered by Xavo: the work is below.
