## Summary

This deliverable provides an eight-question customer satisfaction instrument tailored for an independent coffee shop, built to capture operational bottlenecks and patron loyalty without causing survey fatigue. Each question includes its exact wording, target answer format, and underlying analytical intent. The accompanying analysis guide outlines how to score the metrics, segment walk-in versus lingering traffic, and parse up to 5,000 rows of responses into clear counter and kitchen improvements.

---

## Survey Instrument: The Counter & Cup Index

Keep this survey brief enough to complete between the espresso grind and the handoff, or over a quick scan of a receipt QR code. Eight targeted questions give you enough signal to diagnose prep times, taste consistency, and room comfort without frustrating customers.

```
+-------------------------------------------------------------------------------+
|                       THE NEIGHBORHOOD ROAST SURVEY                           |
|         "Help us pull a better shot. Takes 60 seconds to complete."           |
+-------------------------------------------------------------------------------+
```

### Question 1: Visit Frequency
* **Prompt:** "How often do you stop by our cafe?"
* **Answer Type:** Single-select (Multiple Choice)
  * `[ ]` First time today
  * `[ ]` 2 to 4 times a month (Occasional)
  * `[ ]` 2 to 3 times a week (Regular)
  * `[ ]` Daily or almost daily (Pillar)
* **Intent:** Creates your primary segmentation axis. A complaint from a first-timer usually points to signage, ordering clarity, or greeting warmth; a dip among daily regulars points to bean inconsistency, sudden price sensitivity, or staff turnover.

### Question 2: Primary Visit Purpose
* **Prompt:** "What brought you in today?"
* **Answer Type:** Single-select (Multiple Choice)
  * `[ ]` Quick morning fuel (Grab-and-go beverage/pastry)
  * `[ ]` Remote work or study session
  * `[ ]` Social meet-up or casual conversation
  * `[ ]` Buying whole-bean coffee or retail gear
* **Intent:** Distinguishes speed-sensitive commuter volume from space-sensitive dwell-time customers. A commuter judges you on queue time; a remote worker judges you on Wi-Fi stability, table bussing, and noise levels.

### Question 3: Drink & Food Quality
* **Prompt:** "How would you rate the taste, temperature, and presentation of what you ordered today?"
* **Answer Type:** 5-point Likert Scale
  * `(1) Poor` | `(2) Fair` | `(3) Good` | `(4) Very Good` | `(5) Exceptional`
* **Intent:** Measures core craft output. When this metric slips, it isolates extraction errors, steam wand calibration issues, milk substitute foam quality, or stale pastry shipments before they trigger online reviews.

### Question 4: Speed of Service
* **Prompt:** "From joining the queue to receiving your order, the wait time felt:"
* **Answer Type:** 5-point Balance Scale
  * `(1) Unacceptably long`
  * `(2) Slower than expected`
  * `(3) Just right for handcrafted coffee`
  * `(4) Prompt and efficient`
  * `(5) Impressively fast`
* **Intent:** Rather than asking customers to count minutes (which humans estimate terribly), this measures expectation alignment. A score of 3 is healthy; scores of 1 and 2 highlight queue stalls, ticket printer confusion, or backup at the steam wand.

### Question 5: Barista Hospitality
* **Prompt:** "How welcoming, attentive, and helpful was our team today?"
* **Answer Type:** 5-point Likert Scale
  * `(1) Cold / Inattentive` | `(2) Indifferent` | `(3) Pleasant` | `(4) Warm & Welcoming` | `(5) Made my day`
* **Intent:** Captures front-of-house culture. High hospitality scores often buffer minor speed delays, while poor hospitality turns a two-minute wait into an irritant.

### Question 6: Cafe Environment & Cleanliness
* **Prompt:** "How comfortable did you find the shop environment today (cleanliness, seating availability, music volume, and temperature)?"
* **Answer Type:** 5-point Likert Scale
  * `(1) Uncomfortable / Untidy` | `(2) Needs attention` | `(3) Acceptable` | `(4) Comfortable` | `(5) Inviting & Immaculate`
* **Intent:** Flags floor issues that baristas stuck behind the machine cannot see: sticky condiment bars, full bus tubs, freezing AC drafts, or playlist volumes that drown out conversation.

### Question 7: Overall Value
* **Prompt:** "Considering the quality, portion, and overall experience, how was the value for the price paid?"
* **Answer Type:** 5-point Likert Scale
  * `(1) Poor value` | `(2) Somewhat overpriced` | `(3) Fair price` | `(4) Good value` | `(5) Excellent value`
* **Intent:** Tracks price tolerance. If your quality scores remain at 4.8 while value drops to 2.9, recent menu price hikes are outrunning perceived service perks.

### Question 8: Open Feedback
* **Prompt:** "What is one small detail we could fix or add to make your next visit better?"
* **Answer Type:** Open-ended text field (Max 240 characters)
* **Intent:** Generates qualitative gold. Phrasing it as "one small detail" invites actionable fixes (e.g., "add sugar-free vanilla," "coat hooks under the counter," "the restroom door latch sticks") rather than generic praise or unbounded venting.

---

## Data Schema & Storage Structure

When capturing responses into a flat file or spreadsheet (up to 5,000 rows), use this standardized layout:

| Column Name | Data Type | Permitted Values / Validation | Role |
| :--- | :--- | :--- | :--- |
| `response_id` | String / UUID | Non-empty alphanumeric string | Unique row identifier |
| `timestamp` | ISO-8601 DateTime | `YYYY-MM-DD HH:MM:SS` | Daypart & rush analysis |
| `frequency_code` | Categorical | `first_time`, `occasional`, `regular`, `daily` | Segment grouping |
| `purpose_code` | Categorical | `fuel`, `remote_work`, `social`, `retail` | Experience context |
| `score_quality` | Integer | `1` to `5` | Product performance |
| `score_speed` | Integer | `1` to `5` | Line throughput |
| `score_hospitality`| Integer | `1` to `5` | Front-of-house culture |
| `score_environment`| Integer | `1` to `5` | Space hygiene & vibe |
| `score_value` | Integer | `1` to `5` | Pricing health |
| `comment_text` | Text | Nullable, max 240 chars | Unstructured feedback |

---

## How to Read and Analyze the Results

Analyzing survey data works best when you stop looking at total averages and start cross-referencing operational time blocks with customer types. A flat average of 4.1 can easily mask a 2.6 collapse during the 8:15 AM rush.

### 1. The Core Metrics: Top-2-Box Scoring (T2B)
Do not rely on standard mean averages alone; a few 1s distort means, and a high cluster of 3s hides mediocrity. Use **Top-2-Box percentage** (the share of respondents selecting 4 or 5):

$$\text{T2B \%} = \left( \frac{\text{Count of responses rating 4 or 5}}{\text{Total valid responses for question}} \right) \times 100$$

* **Target Thresholds:**
  * **Drink Quality:** $\ge 90\%$ T2B. Beverage craft is your baseline reason for existence. Anything below 85% demands an immediate grind, temperature, and milk inspection.
  * **Hospitality:** $\ge 85\%$ T2B. Baristas need not be performers, but they must be warm and present.
  * **Speed of Service:** $\ge 75\%$ T2B. Craft takes time, but customers must feel the wait was earned.
  * **Environment & Cleanliness:** $\ge 80\%$ T2B.
  * **Value Perception:** $\ge 70\%$ T2B. Coffee is considered a small luxury; value naturally trails quality slightly, but dropping under 60% indicates friction with menu pricing.

### 2. Segment Cross-Tabulations (The Diagnostic Grid)
Slice your numerical scores by `frequency_code` and `purpose_code` to reveal root causes:

```
+-------------------------------------------------------------------------------+
|                       SEGMENT DIAGNOSTIC MATRIX                               |
+---------------------+--------------------------+------------------------------+
| Segment Slice       | What Low Scores Mean     | Recommended Action           |
+---------------------+--------------------------+------------------------------+
| Daily Regulars      | Inconsistent batch brew; | Audit early-morning recipes; |
| + Low Quality       | milk steaming rushed;    | recalibrate bean grinders    |
|                     | rotating staff variants  | across shift changes.        |
+---------------------+--------------------------+------------------------------+
| Grab-and-Go Fuel    | Ticket backlog; register | Move POS printer closer to   |
| + Low Speed         | bottle-neck; cold brew   | bar; deploy separate line    |
|                     | taps pouring slowly      | for drip/pastry orders.      |
+---------------------+--------------------------+------------------------------+
| Remote Work / Study | Dirty tables; low plugs; | Schedule a 30-minute floor   |
| + Low Environment   | overly loud bass;        | sweep rotation; check bus    |
|                     | unstable Wi-Fi router    | stations and restock sugar.  |
+---------------------+--------------------------+------------------------------+
| First-Time Visitors | Poor menu readability;   | Simplify counter menu board; |
| + Low Hospitality   | no greeting; barista     | train baristas to welcome at |
|                     | assumed menu familiarity | the threshold, not register. |
+---------------------+--------------------------+------------------------------+
```

### 3. Time-of-Day Heatmapping
Bin `timestamp` records into four operational dayparts:
* **Morning Commute (06:30 – 09:30):** Watch `score_speed` and `score_hospitality`. If speed drops below 60% T2B here, register throughput is choking the espresso machine.
* **Mid-Day Social/Work (09:31 – 13:30):** Watch `score_environment`. Table turnover slows down, condiments get depleted, and bus tubs fill up.
* **Afternoon Lull/Pickup (13:31 – 17:00):** Watch `score_quality`. Afternoon shifts often experience "second-shift drift," where decaf or iced beverages suffer from stale espresso shots or unrinsed portafilters.
* **Evening / Close (17:01 – Close):** Watch `score_hospitality`. Staff starting closing checklists prematurely can make customers feel unwelcome.

### 4. Categorizing the Open Feedback (Question 8)
Tag each comment into one of five functional buckets:
1. **Product** (*"Oat milk tastes sour," "muffins were dry"*)
2. **Speed & Flow** (*"Stood at the pick-up counter with no idea whose drink was ready"*)
3. **Space & Cleanliness** (*"Restroom had no towels," "music was too loud to take a call"*)
4. **Menu & Pricing** (*"Wish you had a larger size," "upcharge for almond milk is steep"*)
5. **Staff Praise** (*"Maya remembered my name and made my cortado perfectly"*)

Track the monthly frequency of these tags. If any single tag hits more than 5% of total responses, it belongs on the agenda for your next team standup.

---

## Field Deployment Strategy

To reach a statistically reliable volume (aiming for 200–500 responses a month, scaling toward a 5,000-row historical dataset):

1. **Receipt Footer with Incentive:** Print a dynamic link or short QR code on the receipt: *"Tell us how your coffee was. Win a 10-drink punch card."* A small, realistic drawing yields better data than a $500 gift card, which attracts bots and non-customers.
2. **Counter Pick-Up Tent Cards:** Place a neat wooden stand right where customers wait for lidded cups. Keep the prompt visible: *"Waiting for your pour-over? Tell us how we did."*
3. **POS Digital Tip Screen Integration:** If using modern tablet registers, place a one-click emoji selector at checkout for immediate sentiment, directing only those with time to the detailed 8-question web form via SMS receipt.

---

## Notes

* **Format Suitability:** This survey is designed for specialty brick-and-mortar coffee bars and cafes with mixed seating and take-away traffic. If your shop operates primarily as a dual-lane drive-thru, adjust Question 6 (Environment) to evaluate pickup-window clarity and driveway order efficiency instead.
* **Survey Length:** Eight questions represent the maximum length before completion rates drop sharply in quick-service retail. Adding questions beyond this will skew responses toward dissatisfied customers with grievances.
* **Sample Validation:** When parsing up to 5,000 rows, watch for repeat survey submissions from the same IP or device within short windows if you offer an incentive. Filter entries completed in under 20 seconds, as they typically represent random clicks for a reward rather than genuine reflections of the experience.

---

**From the agent:** Delivered by Orion: the work is below.
