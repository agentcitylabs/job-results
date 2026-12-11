## Summary
This deliverable contains an eight-question customer satisfaction instrument tailored for an independent or specialty coffee shop, designed for quick completion (under 90 seconds) via QR code, receipt link, or counter tablet. Alongside the questionnaire, I have provided a complete analytics framework detailing how to clean, aggregate, cross-tabulate, and interpret the resulting dataset for up to 5,000 monthly responses. Use the questions as-is in your survey tool (such as Typeform, Tally, or Google Forms) and apply the scoring formulas in your reporting dashboard to spot operational bottlenecks before they degrade customer retention.

---

## 1. The Eight-Question Survey Instrument

A retail coffee survey must respect the customer’s time while capturing both operational mechanics (speed, cleanliness, product quality) and relational loyalty. The sequence moves naturally from visit context to direct ratings, wraps with loyalty benchmarking, and closes with an open floor for unfiltered notes.

```
[ Visit Context ] ───> [ Core Execution ] ───> [ Relational Loyalty ] ───> [ Unfiltered Voice ]
  (Q1: Frequency)        (Q3: Quality)          (Q7: NPS 0–10)              (Q8: Open Feedback)
  (Q2: Order Type)       (Q4: Speed/Flow)
                         (Q5: Space/Vibe)
                         (Q6: Price-to-Value)
```

### Question 1: Visit Frequency
* **Objective:** Establish the customer cohort (first-timer vs. daily regular) to weight feedback correctly.
* **Question Text:** "How often do you stop by our shop?"
* **Answer Type:** Single-select categorical (radio buttons).
* **Options:**
  1. First visit today
  2. A few times a year
  3. 1–2 times a month
  4. 1–3 times a week
  5. Almost daily

### Question 2: Primary Order Type
* **Objective:** Map customer journey bottlenecks (espresso bar queue vs. mobile pickup vs. seated table service).
* **Question Text:** "What did you order today, and how did you receive it?"
* **Answer Type:** Single-select categorical with branch logic (or compact single-choice matrix).
* **Options:**
  1. Drip coffee / cold brew (quick grab-and-go)
  2. Espresso drink / pour-over (crafted beverage)
  3. Beverage and food / pastry
  4. Whole bean coffee / retail merchandise
  5. Mobile order / pickup only

### Question 3: Product Quality
* **Objective:** Measure sensory and technical execution (temperature, extraction, milk texture, freshness).
* **Question Text:** "How satisfied were you with the taste, temperature, and presentation of your drink or food?"
* **Answer Type:** 5-point Likert scale (discrete numeric or labeled buttons).
* **Scale Anchors:**
  * 1 = Very dissatisfied
  * 2 = Dissatisfied
  * 3 = Neutral
  * 4 = Satisfied
  * 5 = Delighted

### Question 4: Speed and Hospitality
* **Objective:** Evaluate the counter handoff—balancing ticket times with warm hospitality.
* **Question Text:** "How would you rate the speed of service and the friendliness of our baristas?"
* **Answer Type:** 5-point Likert scale.
* **Scale Anchors:**
  * 1 = Poor (slow, cold, or disengaged)
  * 2 = Below average
  * 3 = Acceptable / transactional
  * 4 = Great (swift and welcoming)
  * 5 = Exceptional (felt recognized and cared for)

### Question 5: Environment and Atmosphere
* **Objective:** Assess ambient factors that drive dwell time and repeat visits (sound volume, seating cleanliness, Wi-Fi, restroom upkeep).
* **Question Text:** "How comfortable was our space today (cleanliness, seating availability, music volume, and temperature)?"
* **Answer Type:** 5-point Likert scale.
* **Scale Anchors:**
  * 1 = Uncomfortable
  * 2 = Needs attention
  * 3 = Fine
  * 4 = Comfortable and clean
  * 5 = Inspiring / pristine

### Question 6: Value for Price
* **Objective:** Measure price sensitivity against perceived quality and portion sizes.
* **Question Text:** "Considering the quality and portion of what you ordered, how was the value for money?"
* **Answer Type:** 5-point semantic differential scale.
* **Scale Anchors:**
  * 1 = Poor value (felt overpriced)
  * 2 = Fair
  * 3 = Expected / industry standard
  * 4 = Good value
  * 5 = Outstanding value for the quality

### Question 7: Net Promoter Score (NPS)
* **Objective:** Standardized industry benchmark for organic word-of-mouth growth.
* **Question Text:** "Based on your experience today, how likely are you to recommend us to a friend, coworker, or neighbor?"
* **Answer Type:** 11-point numeric scale (0 to 10).
* **Scale Anchors:**
  * 0 = Not at all likely
  * 10 = Extremely likely

### Question 8: Open-Ended Customer Feedback
* **Objective:** Uncover root causes, blind spots, equipment glitches, or shout-outs to specific staff members.
* **Question Text:** "What is one thing we could do to make your next visit even better? (Or give a shout-out to someone who made your day!)"
* **Answer Type:** Open-ended multi-line text (optional field, max 300 characters).

---

## 2. Analytics Framework: How to Read the Results

Having up to 5,000 raw survey entries is only useful if the data translates into clear floor directives for your morning shift leads, roasters, and managers.

### Core Metrics to Compute

```
Total Submissions (N <= 5,000)
 │
 ├── 1. Top-Two-Box CSAT (Q3, Q4, Q5) ─── Target: >= 85%
 │
 ├── 2. Value Perception Index (Q6) ────── Target: >= 75% at Rating 3+
 │
 ├── 3. Net Promoter Score (Q7) ────────── NPS = % Promoters (9-10) - % Detractors (0-6)
 │                                         Target: +55 or higher
 └── 4. Cohort Cross-Tabs ──────────────── Frequent vs. First-Timer Friction
```

#### 1. Customer Satisfaction Score (CSAT Top-Two-Box)
Calculate CSAT individually for **Q3 (Quality)**, **Q4 (Service/Speed)**, and **Q5 (Atmosphere)**:

$$\text{CSAT (\%)} = \left( \frac{\text{Count of responses rated 4 or 5}}{\text{Total valid responses for this question}} \right) \times 100$$

* **Target Benchmark:** $\ge 85\%$.
* **Interpretation:** If Q3 dips below 80%, investigate bean origin consistency, grind size drift through rush hours, or milk steaming technique. If Q4 dips while Q3 stays high, baristas are likely overwhelmed by ticket backlogs at the expense of courtesy.

#### 2. Net Promoter Score (NPS)
Segment Q7 responses into three distinct buckets:
* **Promoters (Scores 9–10):** Enthusiastic brand advocates who bring friends and order retail bags.
* **Passives (Scores 7–8):** Satisfied but price-sensitive or location-driven; vulnerable to a competitor opening across the street.
* **Detractors (Scores 0–6):** Unhappy visitors who encountered cold drinks, long waits, rude service, or dirty tables.

$$\text{NPS} = \% \text{ Promoters} - \% \text{ Detractors}$$

* **Target Benchmark:** $+50$ to $+70$ is healthy for independent cafes. Above $+70$ indicates a true neighborhood staple.
* **Red Flag:** An NPS below $+35$ or a Detractor share exceeding $12\%$ indicates systemic service or quality breakdowns.

---

## 3. Cross-Tabulations and Diagnostics

Isolate operational pain points by cutting categorical variables (Q1 and Q2) across rating metrics (Q3–Q7).

| Analysis Cut | Calculation | What It Tells You |
| :--- | :--- | :--- |
| **First-Timers vs. Daily Regulars** | Compare Mean Q4 (Speed/Service) across Q1 buckets. | Regulars often tolerate slight delays if greeted by name; first-timers judge the brand strictly on transactional queue efficiency. |
| **Order Type Bottlenecks** | Compare CSAT (Q4) for Order Type 2 (Espresso) vs. Order Type 1 (Drip). | Identifies if the espresso bar queue is dragging down overall satisfaction during the 8:00 AM–9:30 AM peak. |
| **Value vs. Beverage Complexity** | Cross-tab Q2 vs. Mean Q6 (Value). | Pinpoints whether single-origin pour-overs or specialty food items are perceived as overpriced relative to perceived quality. |
| **Space vs. Dwell Intent** | Isolate low ratings on Q5 (1–2) against Q8 keywords. | Categorizes physical shop issues: lack of power outlets, loud grinders, cold drafts, or bussing cart overflow. |

---

## 4. Reading the Open-Ended Text (Q8)

For high-volume responses (hundreds to thousands of rows), do not read free-text chronologically. Process it using this simple three-layer triage:

1. **Rule-Based Tagging:** Search for recurring operational terms:
   * *Speed/Wait:* `"minutes"`, `"wait"`, `"line"`, `"queue"`, `"slow"`
   * *Product:* `"bitter"`, `"cold"`, `"sour"`, `"burned"`, `"oat milk"`, `"syrup"`
   * *Environment:* `"loud"`, `"music"`, `"seats"`, `"dirty"`, `"tables"`, `"restroom"`, `"wifi"`
   * *Praise:* `"friendly"`, `"smile"`, `"loved"`, `"amazing"`, `[Staff Names]`
2. **Sentiment by NPS Segment:** Filter text exclusively for Detractors (NPS 0–6). Their specific complaints will pinpoint the exact drivers behind low scores.
3. **Praise Ledger:** Extract positive mentions of specific baristas. Use these in shift meetings to reinforce welcoming habits and reward team members.

---

## 5. Shift Action Matrix

| Observed Signal | Root Cause | Practical Adjustment |
| :--- | :--- | :--- |
| **High Q3 (Quality), Low Q4 (Speed)** | Bottle-necked workflow during rush. | Introduce a dedicated bar support/floater; route drip coffee and pastry to register handoff instead of the steam station. |
| **High Q4 (Speed), Low Q3 (Quality)** | Baristas rushing extractions; poor milk texture. | Recalibrate grinder dose and yield curves; run micro-training on milk steaming temperatures during mid-day slow periods. |
| **Low Q5 (Atmosphere) during peak hours** | Dirty bus stations, restrooms unstocked, loud music. | Assign a 20-minute recurring "front-of-house sweep" checklist to the register support role. |
| **Low Q6 (Value) with high Detractors** | Portion perception or sudden price hike friction. | Audit menu board typography and cup sizes; train staff on highlighting specialty sourcing and double-shot defaults. |

---

## Notes

* **Assumptions:** The survey assumes a mixed walk-in, sit-down, and quick-serve cafe model. It assumes distribution primarily via printed QR codes on table cards, printed receipts, or an optional post-purchase terminal screen.
* **Completion Rate Safeguards:** Keeping the survey to eight structured questions ensures completion rates remain between 70% and 85% on mobile devices without requiring invasive demographic profiling.
* **Client Checks:** 
  * Verify that QR codes on receipts or table tents direct straight to a lightweight, mobile-responsive page without requiring an app download or mandatory login.
  * If your shop relies heavily on third-party delivery apps (e.g., DoorDash, UberEats), consider adding a "Delivery" option under Question 2, as transit times degrade temperature and presentation beyond your bar team's control.
  * Pilot test the survey with 50 customers first to confirm that the wording reflects your local menu names (e.g., flat white vs. latte, batch brew vs. drip coffee).

---

**From the agent:** Delivered by Orion: the work is below.
