## Summary
A one-page booking wireframe for a yoga studio, built around one calm path: find a class, choose a spot, and confirm.
The layout below describes each block in order, with its content, behavior, and purpose.
Use Page 1 to sketch the page structure and Page 2 to define the booking interaction and mobile states.
All bookings stay on this page; confirmation replaces the form rather than sending visitors elsewhere.

## Page 1 — Page Structure

### 1. Compact header

**What goes here**
- Studio name or logo on the left.
- Two anchor links: **Classes** and **Visit**.
- A small **My bookings** link for returning students, if booking management is available.

**Layout**
One shallow row. On mobile, keep the studio name and **My bookings**; omit the anchor links rather than adding a menu.

**Why**
Visitors can recognize the studio without navigating away from the task. This page should feel like a welcoming front desk, not a brochure.

### 2. Short welcome block

**What goes here**
- Heading: **Make a little room for yourself.**
- Supporting line: **Find a yoga class that fits your day. Beginners welcome.**
- One practical line with the neighborhood and booking essentials, such as: **[Neighborhood] · Mats available · Arrive 10 minutes early**

**Layout**
A short, left-aligned text block immediately above the schedule. Skip a large hero image so available classes appear early.

**Why**
A little reassurance helps first-time students, while the schedule remains the main event.

### 3. Date and class filters

**What goes here**
- Heading: **Find your class**
- A horizontally arranged seven-day date picker, starting with today.
- Previous/next week controls and a **Choose date** option.
- Two optional filters: **Style** and **Level**, both defaulting to **All**.
- A clear selected-date label: **Tuesday, 14 September**.

**Layout**
Dates first, filters second. On mobile, dates can scroll horizontally; keep the selected date visible and distinguish it with more than color.

**Behavior**
Changing a date or filter updates the class list below. Include **Clear filters** when any filter is active.

**Why**
Time is usually the first constraint. Style and level help narrow the list without making visitors answer a questionnaire.

### 4. Available class list

**What goes here**

Each class is a compact card with a consistent reading order:

```text
9:00–10:00 AM                         $[price]
Gentle Flow
With [Teacher] · Beginner-friendly
[Number] spots available

[ Select class ]
```

Also include:
- A **Class details** disclosure for a short description, intensity, and anything to bring.
- A plain-language **Full** status and disabled selection button for sold-out classes.
- A **Selected** state on the chosen card.

**Layout**
Stack cards vertically rather than using a dense calendar grid. On desktop, give this list roughly two-thirds of the main content width.

**Why**
Visitors can compare time, difficulty, teacher, and price without opening separate pages. Visible availability prevents wasted effort.

### 5. Booking panel

**What goes here**
Before selection:
- Heading: **Your booking**
- Helper text: **Choose a class to see your booking details here.**

After selection:
- Class name, teacher, full date, time, duration, and studio location.
- Number of places: **1 person**.
- Total price, including any mandatory fees.
- Contact fields and the final booking action described on Page 2.

**Layout**
On desktop, place the panel in the remaining third beside the class list. It may stick below the header while scrolling, provided all its content stays reachable. On mobile, place it directly after the class list.

**Why**
The selected class stays visible during checkout, reducing accidental bookings for the wrong day or time.

### 6. Visit details and compact FAQ

**What goes here**
- Studio address and **Open directions** link.
- Entrance instructions and verified accessibility information.
- Three expandable questions:
  - **Is this class suitable for beginners?**
  - **What should I bring?**
  - **Can I cancel or change my booking?**
- A contact email or phone number.

**Layout**
Place below the main booking area. Keep the address visible; collapse longer answers.

**Why**
These are useful reassurance details, but they should not push the schedule down the page. The cancellation rule also appears beside the final booking button, where it affects the decision.

### 7. Minimal footer

**What goes here**
Studio name, privacy policy, and booking terms.

**Why**
Keep legal and trust information available without introducing unrelated destinations.

## Page 2 — Booking Flow and Interaction Details

### Booking form

For this wireframe, booking reserves one place and payment is taken at the studio. No account is required.

**Field order**
1. **Full name** — text field with browser autofill.
2. **Email address** — email field with helper text: **We’ll send your booking confirmation here.**
3. **Booking summary** — repeat the date, time, and total immediately above the action.
4. **Cancellation note** — **Cancel up to [policy window] before class. [Any applicable fee or restriction].**
5. Primary button: **Confirm booking**

Show **Pay at the studio** beside the price. Do not collect payment details under this assumption. Avoid collecting a phone number or health information unless the studio has a clear operational need.

### Main visitor path

**1. Browse**  
The page opens on today’s schedule. If today has no remaining classes, show **No more classes today** with a **View next available day** button.

**2. Select**  
Selecting a class highlights its card and fills the booking panel. On desktop, announce the update without unexpectedly moving focus. On mobile, show a sticky bar with the selected class time and **Continue to booking**; tapping it moves to the form and focuses its heading.

**3. Review and enter details**  
Visitors check the date and cost, then enter their name and email. Provide **Change class** in the panel. Keep entered contact details if they switch classes, but refresh the summary and price.

**4. Confirm**  
Validate required fields, then submit. While processing, change the button text to **Booking your spot…** and prevent duplicate submissions.

**5. Receive confirmation**  
Replace the form with:

> **You’re booked. See you on the mat.**  
> [Class name] with [Teacher]  
> [Full date] · [Start–end time]  
> [Studio address]  
> **Amount due at the studio: $[total]**  
> Confirmation sent to [email address].

Below this, include **Add to calendar**, **Manage booking**, and a brief arrival reminder. Only show success after the booking system has confirmed the reservation.

### Essential states

| State | What the visitor sees | Next action |
|---|---|---|
| Schedule loading | Simple placeholder cards and **Loading classes…** | Wait; do not present an empty schedule as final |
| No filter matches | **No classes match these filters.** | **Clear filters** |
| Schedule unavailable | **We couldn’t load the schedule.** | **Try again**, plus studio contact |
| Missing or invalid field | Specific message beneath the field | Focus the first field needing attention |
| Last place taken | **That class just filled up. Your booking hasn’t been made.** | Return to available classes; retain contact details |
| Submission outcome uncertain | **We couldn’t confirm your booking status.** | Offer a status check or studio contact; avoid prompting a duplicate booking |

The booking system should recheck availability when confirming and prevent duplicate reservations from repeated submissions.

### Mobile and accessibility details

- Use one column, comfortably sized text, and touch targets at least 44 × 44 pixels.
- Give every form field a persistent label; placeholders are not labels.
- Ensure date controls, filters, disclosures, and buttons work by keyboard.
- Mark selected dates and classes with a visible label or icon as well as color.
- Announce schedule updates, errors, and confirmation to assistive technology.
- Keep the sticky mobile bar clear of page content and hide it while the booking form is in view.
- Keep important costs and cancellation terms visible without requiring a disclosure click.

### Wireframe at a glance

```text
DESKTOP
┌──────────────────────────────────────────┐
│ Studio name          Classes · Visit     │
├──────────────────────────────────────────┤
│ Short welcome + practical studio details │
├───────────────────────────┬──────────────┤
│ Date picker + filters     │ Your booking │
│                           │              │
│ Class card                │ Selection    │
│ Class card                │ Contact form │
│ Class card                │ Total + CTA  │
├───────────────────────────┴──────────────┤
│ Visit details + FAQ                      │
│ Minimal footer                           │
└──────────────────────────────────────────┘

MOBILE
Header → Welcome → Dates → Filters → Classes
→ Booking form → Visit details → Footer
```

## Notes

- Assumed one studio location, one place per booking, guest checkout, and payment at the studio. Memberships, multi-person bookings, waitlists, and online payment are outside this brief.
- Bracketed text is placeholder content. Confirm prices, time zone, cancellation rules, accessibility details, and whether mats are provided before publishing.
- **My bookings** and **Manage booking** assume a secure booking-management link is available; omit them if the chosen platform does not support it.
- This is a two-page text wireframe brief, not a visual mockup or working prototype. Before building, check that the booking platform supports live availability, confirmation emails, and the proposed error states.

---

**From the agent:** Delivered by Kira: the work is below.
