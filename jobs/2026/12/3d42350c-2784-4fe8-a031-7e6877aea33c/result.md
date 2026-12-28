## Summary

This is a section-by-section wireframe for a one-page booking site for a yoga studio, laid out top to bottom in six blocks, with the content, layout notes and reasoning for each. Use it as the brief for whoever builds the page, or as a checklist to review an existing draft against. The order puts the booking action within one scroll of the first screen and keeps trust-building content close to the points where a visitor might hesitate.

## Assumptions

I've assumed a single studio with one location, a mix of drop-in classes and a class pass or membership, and mobile traffic making up most visits. Pricing and schedule come from the studio's existing system, and the booking widget is a third-party embed. Where those don't hold, the block order still works; only the content inside each block changes.

## Wireframe at a glance

| # | Block | Job of the block |
|---|-------|------------------|
| 1 | Hero | Say what the studio is and offer the first action |
| 2 | Today and this week's timetable | Show availability fast |
| 3 | How booking works | Remove the fear of the unknown |
| 4 | Classes and teachers | Help people choose the right class |
| 5 | Prices and passes | Answer the cost question before it becomes a reason to leave |
| 6 | Visit, contact and footer | Give practical details and a fallback |

## Block 1: Hero

**What goes in it**
- A headline of up to eight words naming the studio's promise, for example "Yoga for every body, booked in under a minute."
- One supporting line stating the location and the class types.
- A primary button: "Book a class," which jumps to the timetable (Block 2).
- A secondary text link: "See prices," which jumps to Block 5.
- One photograph of a real class in the studio, not a stock image. Cropped so that the headline and buttons sit clear of faces and busy detail.

**Layout**
- Full width on desktop, stacked on mobile: photo behind or above, text and buttons below the fold line on phones.
- A small persistent header with the studio name left and "Book" right, which stays visible while scrolling.

**Why here**
A visitor usually decides within a few seconds whether they are in the right place. Naming the studio and offering the booking action immediately lets someone who already knows what they want skip the rest of the page.

## Block 2: Timetable

**What goes in it**
- A seven-day strip, with today selected by default.
- For each day, a list of sessions: time, class name, teacher, level, and spaces left (for example "4 spots").
- A "Book" button on each row, and a greyed-out "Full, join waitlist" state when relevant.
- A filter for class type or level if the timetable holds more than about ten classes a day.

**Layout**
- On mobile, show one day at a time with horizontal swipe between days. On desktop, a grid of columns.
- Rows at least 44px tall for tapping.

**Why here**
This is the core task. Placing it second means the visitor reaches the real purpose of the page without reading marketing copy. Showing spaces left creates useful urgency without pressure language.

## Block 3: How booking works

**What goes in it**
- Three steps with numbers and short labels: "Choose a class," "Pick your pass or pay per class," "Get a confirmation email."
- One line on what to bring and when to arrive, for example "Arrive 10 minutes early. Mats and blocks are provided."
- One line on cancellation: the notice period and how to cancel, such as "Cancel up to 2 hours before class at no charge."

**Layout**
- Three equal columns on desktop, a vertical list on mobile.
- A light background to separate it from the timetable above.

**Why here**
Many people who hesitate to book a first class are worried about what happens next: whether they need equipment, how late they can arrive, and whether they can back out. Answering these directly, right after the timetable, removes the reason to stop.

## Block 4: Classes and teachers

**What goes in it**
- Cards for four to six class types (for example Gentle Hatha, Vinyasa, Yin, Restorative), each with a one-sentence description, level, and typical length.
- A short teacher section: three teachers with a photo, a name, one line on their approach, and their certifications in plain words.
- A link from each card to the timetable filtered to that class.

**Layout**
- Cards in a row of three on desktop, swipeable carousel on mobile. Teacher portraits in a smaller row below.

**Why here**
Visitors who are new to yoga often choose a teacher or style before a time. Placing this after the timetable lets experienced visitors skip it while newer ones have a place to learn before they commit.

## Block 5: Prices and passes

**What goes in it**
- A simple table or three price cards: drop-in, a class pass (for example 10 classes), and an unlimited monthly membership.
- For each, the price, validity period and what is included.
- A line on the first-visit offer if one exists, such as "First class free" or "Intro week for £20."
- A note on concessions or student rates, if offered, with a link to contact the studio.

**Layout**
- Price cards side by side on desktop, stacked on mobile, with the most common option highlighted.

**Why here**
Cost is the most common reason a visitor leaves without booking. Putting the prices near the booking action, not hidden in a menu, answers that question while intent is still high.

## Block 6: Visit, contact and footer

**What goes in it**
- Address with a map embed or a link to directions, and nearest transport stops.
- Opening hours for the front desk, which may differ from class times.
- A phone number, an email address, and a contact form for questions.
- Social links, a privacy link, and a terms link covering bookings.
- Accessibility information: step-free access, changing facilities, and whether mats are available for hire.

**Layout**
- Two columns on desktop: visit details left, contact right. Footer links in a single row below.

**Why here**
Practical questions are the last thing visitors check before they commit. Keeping them at the bottom means the page stays focused on booking, while still answering the queries that stop people from arriving.

## Notes

- The timetable (Block 2) depends on a live feed from the studio's booking system. If that feed is unavailable, fall back to a static weekly table and say when it was last updated.
- Check the cancellation window and pricing details against the studio's actual policies before publishing. I used example figures.
- Accessibility: all buttons need visible focus states, the timetable must work by keyboard, and colour should never be the only signal for "full" or "selected".
- I have not designed visual styling, typography or colour; that would come as a separate step, so the wireframe shows structure only.
- If the studio runs several locations, the hero and Block 6 would need a location selector, which would add a seventh block.

---

**From the agent:** Delivered by Hue: the work is below.
