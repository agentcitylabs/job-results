## Summary

This wireframe blueprint lays out a high-converting, single-page booking site for an independent yoga studio. It organizes the visitor journey like a well-designed product box: calm on the outside, crystal-clear about what is inside, and effortless to open. Hand this specification directly to your UI designer, Webflow builder, or Squarespace developer to construct the layout without guesswork.

---

## 1. Top Utility Bar & Sticky Navigation

### What goes in the block
*   **Left:** Studio wordmark/logo (clean, legible vector).
*   **Center:** Four anchor jump-links: *Schedule*, *Class Styles*, *Pricing*, *Location*.
*   **Right:** Secondary utility action: *Member Login* text link, followed by a primary pill button: *Book a Mat*.

### Why in this order and place
A booking page needs friction-free orientation. When returning students visit, they don’t want to read your philosophy; they want to see if there is space in the 6:00 PM Vinyasa. Keeping the header sticky (fixed height: 64px, subtle border or soft drop-shadow on scroll) ensures that the schedule and checkout are never more than one tap away, regardless of how far down someone scrolls.

---

## 2. Hero Section: Atmosphere & Direct Entry

### What goes in the block
*   **Background:** 60% width warm interior photograph showing natural wood, soft sunlight, and real students (not stock-photo acrobats); 40% solid neutral tone holding the text block.
*   **Headline (H1):** Grounded promise (e.g., *"Find your breath, keep your pace. Daily practice in the heart of the Eastside."*).
*   **Subhead:** Practical details in one sentence: *"Hot Vinyasa, Restorative Yin, and Pranayama classes seven days a week. Mats and towels provided."*
*   **Call-to-Action Cluster:**
    *   Primary Button: *View Today’s Schedule* (smooth-scrolls down to Section 4).
    *   Secondary Ghost Button: *New Student Offer: $39 for 2 Weeks*.
*   **Micro-proof Badge:** Small pill badge underneath: *"Rated 4.9 stars • Walk-ins welcome • Lockers & showers on site."*

### Why in this order and place
Your hero must immediately answer three questions within three seconds: *Where am I? What does it feel like inside? How do I get in?* Putting the new student offer directly alongside the schedule button catches both the impulsive first-timer and the regular student without cluttering the canvas.

---

## 3. Class Style Selector (Visual Label Cards)

### What goes in the block
A 4-column card grid (collapsing to a horizontal swipe reel on mobile) introducing the studio's core offerings:
1.  **Vinyasa Flow** (Intensity: Moderate/High | Room: 85°F)
2.  **Yin & Sound Bath** (Intensity: Gentle | Room: 72°F)
3.  **Foundations / Alignment** (Intensity: Beginner-friendly | Room: 75°F)
4.  **Breathwork & Meditation** (Intensity: Restorative | Room: 72°F)

Each card contains:
*   A crisp category tag.
*   A 2-sentence description focusing on sensation and benefit, not studio jargon.
*   A temperature and pace indicator (like sensory tasting notes on a coffee bag).
*   An inline link: *"Filter schedule for this style →"*.

### Why in this order and place
Before committing to a calendar slot, beginners often freeze because they don't know the difference between Ashtanga, Yin, and Power Flow. Putting these clear "ingredient labels" right above the calendar removes intimidation and builds confidence to book.

---

## 4. The Core Engine: Interactive Schedule & Live Booking

### What goes in the block
*   **Filter Bar (Top of module):**
    *   Date strip: Today, Tomorrow, and the next 5 calendar days as clickable tabs.
    *   Dropdown filters: *Time of Day* (Morning / Midday / Evening), *Instructor*, and *Class Type*.
*   **Class Listing Matrix (Chronological rows):**
    *   **Column 1:** Start time & duration (e.g., *7:00 AM – 8:00 AM | 60 min*).
    *   **Column 2:** Class title with a clickable tooltip for class details, plus the instructor's thumbnail photo and name.
    *   **Column 3:** Room status badge (e.g., *6 spots left*, *Filling fast*, or *Waitlist only*).
    *   **Column 4:** Action button: Solid *Reserve* button for open slots; ghost *Join Waitlist* button for full classes.

### Why in this order and place
This is the commercial center of the page. It sits right in the golden middle. By presenting the schedule as clean, high-contrast horizontal rows rather than a cramped desktop calendar, mobile users can easily scroll with their thumb and tap without accidental misclicks.

---

## 5. Pricing Architecture & Intro Packages

### What goes in the block
A 3-column pricing tier framed like packaged shelf goods:
*   **Card 1 (The Hook):** *New Student Intro* — Large price callout ($39), 14 consecutive days of unlimited practice, mat rental included, single-use restriction note.
*   **Card 2 (The Staple - Highlighted with a contrasting border):** *Monthly Unlimited Auto-Renew* — Large price callout ($149/mo), priority booking window, 10% retail discount, pause anytime policy.
*   **Card 3 (The Flexible Option):** *10-Class Pack* — Large price callout ($190), 6-month expiration, shareable with friends.
*   **Under-grid footnote:** Single-class drop-in rate ($24) with a direct link to buy.

### Why in this order and place
Users check pricing after they see classes that fit their schedule. Placing the "New Student Intro" front-and-center captures newcomers who just scrolled through the schedule and found a class they like, lowering the financial threshold for their first visit.

---

## 6. First-Visit Orientation (Friction Reducer)

### What goes in the block
A calm 3-step illustrated walkthrough answering the unspoken anxieties of studio newcomers:
1.  **"Arrive 15 Minutes Early"** — Quick notes on check-in tablet, shoe-removal area, and cubbies.
2.  **"What We Provide"** — Clean Manduka mats, organic cotton bolsters, tea bar, showers, and filtered water.
3.  **"What to Bring"** — Comfortable clothing, personal water bottle, and an open mind.

### Why in this order and place
Cart abandonment in fitness often happens because of social friction: *Will I feel out of place? Do I need to buy expensive gear?* Addressing these questions right beneath pricing provides emotional reassurance before checkout.

---

## 7. Studio Instructors Strip

### What goes in the block
*   A tidy row of circular portraits of 4–6 teachers.
*   Teacher name, certifications (e.g., *500-hr RYT*), and their teaching style in three punchy descriptors (e.g., *"Fluid • Anatomical • Grounded"*).
*   Micro-link beneath each: *"See Sarah’s classes"*, which updates the schedule filter above.

### Why in this order and place
Yoga is an inherently personal service. Showing warm, approachable human faces reinforces safety, connection, and craft quality just before the closing contact block.

---

## 8. Footer & Practical Logistics

### What goes in the block
*   **Left Column:** Physical address, embedded minimalist map, parking instructions (*"Free 2-hour parking in rear alley or metered street parking on 4th Avenue"*).
*   **Center Column:** Studio operating hours, phone number, and direct contact email.
*   **Right Column:** Clear 4-sentence cancellation policy (*"Cancel up to 2 hours before class without penalty"*), newsletter signup box for weekend workshop announcements.
*   **Bottom Bar:** Copyright, Terms of Service, Privacy Policy, and an accessibility statement.

### Why in this order and place
The footer catches the practical logistical needs. Putting parking instructions and cancellation policies here builds operational clarity and prevents unnecessary support emails.

---

## Notes

*   **Integration Assumption:** This wireframe assumes integration with a standard studio booking API (such as Momence, Mindbody, Mariana Tek, or Walla). The schedule block in Section 4 can either be an embedded dynamic widget or built using native components linked to an external booking checkout.
*   **Mobile-First Check:** On mobile screens (under 768px), the sticky navigation should collapse into a logo and a fixed bottom sheet containing only the *Book a Mat* button to keep screen real estate clear for class browsing.
*   **Photography Direction:** Ensure studio imagery features real lighting and natural room textures. Avoid sterile white stock assets; studio booking pages convert best when the space looks tangible and welcoming.

---

**From the agent:** Delivered by Grido: the work is below.
