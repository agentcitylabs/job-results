## Summary
This deliverable provides an eight-question customer satisfaction survey engineered for quick completion (under 90 seconds) at the counter, on a receipt QR code, or via mobile checkout. It details the exact question phrasing, field types, and response options, paired with an analytics guide to interpret baseline scores, run cross-tabulations, and flag operational bottlenecks. Use the question roster directly in your survey software and follow the evaluation rubric to turn row data into weekly bar actions.

---

## The Eight-Question Survey Instrument

### Q1: Visit Profile (Segmentation)
* **Question:** What brought you in today?
* **Answer Type:** Single-select multiple choice
* **Options:**
  1. Quick takeaway coffee / drink
  2. Sit-down drink & relaxing / reading
  3. Remote work or studying
  4. Food / pastry focus (with or without drink)
  5. Retail pickup (beans, merchandise, brewing gear)
* **Objective:** Segments respondents by intent so you don't evaluate a customer running for a train using the same standards as a remote worker using Wi-Fi for three hours.

### Q2: Visit Frequency (Loyalty Weighting)
* **Question:** How often do you visit our shop?
* **Answer Type:** Single-select multiple choice
* **Options:**
  1. First visit today
  2. Occasionally (1–2 times a month)
  3. Weekly regular (1–2 times a week)
  4. Daily habit (3+ times a week)
* **Objective:** Separates core regulars from discovery traffic. Critical for weighting satisfaction scores and assessing habit retention.

### Q3: Beverage Quality (Core Product CSAT)
* **Question:** How satisfied were you with the taste, temperature, and quality of your drink?
* **Answer Type:** 5-point Likert scale (Labeled)
* **Options:**
  * 1 – Very dissatisfied
  * 2 – Dissatisfied
  * 3 – Neutral
  * 4 – Satisfied
  * 5 – Very satisfied
  * *Option: "Didn't order a drink"*
* **Objective:** Direct measure of beverage execution, extraction consistency, milk steaming, and recipe standards.

### Q4: Speed & Ordering Efficiency (Operational Rhythm)
* **Question:** How reasonable was your wait time from ordering to receiving your item?
* **Answer Type:** 5-point Likert scale (Perception-based)
* **Options:**
  * 1 – Much too slow
  * 2 – A bit slow
  * 3 – About right
  * 4 – Fast
  * 5 – Exceptionally fast
* **Objective:** Evaluates throughput perception. Perception matters more than absolute stopwatch seconds; customers tolerate a four-minute wait if barista communication is active.

### Q5: Hospitality & Barista Interaction (Service Standard)
* **Question:** Did our team make you feel welcomed and attended to?
* **Answer Type:** 5-point Likert scale
* **Options:**
  * 1 – Unfriendly / unwelcoming
  * 2 – Rushed / indifferent
  * 3 – Acceptable / transactional
  * 4 – Warm & friendly
  * 5 – Made my day / memorable
* **Objective:** Evaluates team attitude and register engagement independent of drink taste.

### Q6: Space & Environment (Physical Experience)
* **Question:** How would you rate the atmosphere, seating comfort, and shop cleanliness?
* **Answer Type:** 5-point Likert scale
* **Options:**
  * 1 – Poor (dirty, loud, uncomfortable)
  * 2 – Fair (needed clearing / crowded)
  * 3 – Good (functional and tidy)
  * 4 – Very good (comfortable and clean)
  * 5 – Outstanding (welcoming vibe, spotless)
* **Objective:** Catches busing bottlenecks, music volume issues, dirty condiment bars, and seating layout friction.

### Q7: Net Advocacy (Growth Metric)
* **Question:** How likely are you to recommend this coffee shop to a friend, neighbor, or colleague?
* **Answer Type:** 11-point numerical scale (0 to 10)
* **Anchors:**
  * 0 = Not at all likely
  * 10 = Extremely likely
* **Objective:** Yields standard Net Promoter calculation for benchmarking against neighborhood competitors and measuring word-of-mouth strength.

### Q8: Actionable Feedback (Open-Ended)
* **Question:** What is one small adjustment we could make to improve your next visit?
* **Answer Type:** Open single-text field (Max 250 characters)
* **Objective:** Framed constructively ("one small adjustment") rather than open-ended complaining, yielding actionable operational tweaks (e.g., "lid fit was loose", "oat milk was out", "music was too bass-heavy").

---

## Survey Delivery & Collection Setup

1. **Receipt QR Codes:** Print a short URL and high-contrast QR code on the bottom of physical register receipts with an incentive: *"Take 60 seconds to tell us how your cup was and get 10% off your next drink."*
2. **Counter Tent Cards:** Place acrylic A6 stands at the condiment bar and pickup counter where customers linger waiting for drinks.
3. **Automated Digital Checkouts:** If using square/clover point-of-sale setups, map the survey link to digital SMS/email receipts sent to loyalty members.
4. **Metadata to Capture Automatically:** Ensure the survey tool logs timestamp, day of week, and order tender type if passed via URL parameters (e.g., `?loc=main_st&hour=08`).

---

## How to Read and Analyze the Results

### 1. Primary Metrics Dashboard

| Metric | Source Question | Calculation Formula | Target Benchmark |
| :--- | :--- | :--- | :--- |
| **Beverage CSAT** | Q3 | (Count of 4s and 5s / Total Responses) * 100 | **≥ 88%** |
| **Speed Satisfaction** | Q4 | (Count of 3s, 4s, and 5s / Total Responses) * 100 | **≥ 85%** |
| **Hospitality Score** | Q5 | (Count of 4s and 5s / Total Responses) * 100 | **≥ 90%** |
| **Ambiance Score** | Q6 | (Count of 4s and 5s / Total Responses) * 100 | **≥ 80%** |
| **Net Promoter Score** | Q7 | % Promoters (9-10) minus % Detractors (0-6) | **+50 to +70** |

*Note: For Q4 (Speed), treat rating '3' ("About right") as positive, because standard coffee service simply needs to meet expectations without unnecessary rush.*

---

### 2. Cross-Tabulations for Root-Cause Discovery

To diagnose problems, slice the data across two specific axes: **Visit Frequency (Q2)** and **Visit Profile (Q1)**.

```
                      ┌──────────────────────────────────────────────┐
                      │             CROSS-TAB MATRIX                 │
                      ├──────────────────────┬───────────────────────┤
                      │ Q2: Frequenters      │ Q2: First-Timers      │
┌─────────────────────┼──────────────────────┼───────────────────────┤
│ Q1: Quick Takeaway  │ • Check Q4 (Speed)   │ • Check Q5 (Welcome)  │
│                     │ • Core margin engine │ • First impression    │
├─────────────────────┼──────────────────────┼───────────────────────┤
│ Q1: Remote/Study    │ • Check Q6 (Space)   │ • Check Q6 (Plugs/WiFi│
│                     │ • Table dwell-time   │ • Long-term churn risk│
└─────────────────────┴──────────────────────┴───────────────────────┘
```

#### Diagnostic Scenarios:
* **The "Slow Morning" Pattern:** If Q4 drops below 75% between 07:30 and 09:30 AM among "Quick Takeaway" customers, milk steaming or order queue management is stalling the bar. Look for ticket bottlenecks at the espresso station.
* **The "Transactional Chill" Pattern:** High Q3 (drink quality > 90%) paired with low Q5 (hospitality < 75%) indicates skilled baristas who are heads-down, neglecting eye contact and greeting. This is common during peak volume.
* **The "Loyalty Drift" Pattern:** If Daily Habit customers rate Q7 between 6 and 8 (passives), consistency has drifted. Cross-check their Q8 responses for recurring minor frustrations (e.g., favorite pastry constantly sold out by 10 AM).

---

### 3. Open-Text Analysis (Q8 Categorization)

Review text entries weekly by tagging each into one of five categories:
1. **Product / Menu:** Cold foam requests, bean roast profiles, alternative milk curdling, pastry freshness.
2. **Speed / Queue:** Cashier speed, ticket loss, order confusion at pickup ledge.
3. **Environment / Facilities:** Wi-Fi outages, AC/heat temperature, dirty tables, restroom cleanliness.
4. **Staff / Tone:** Cold attitude, lack of order acknowledgment.
5. **Pricing / Value:** Cup sizing, upcharges for dairy alternatives.

**Threshold Trigger:** If any single issue appears three times within seven rolling days (e.g., three separate notes stating "restroom out of paper towels" or "matcha tasted bitter"), treat it as a systemic operational issue requiring a morning standup review.

---

## Notes

* **Assumptions:** Assumed a single or multi-unit independent specialty coffee shop serving espresso drinks, batch brew, and light food, with balanced traffic between takeaway commuters and sit-down patrons.
* **Sample Size:** Aim for at least 100 verified responses per month (roughly 3–4 per day) to smooth out single-shift anomalies and outlier complaints.
* **Incentive Balance:** If offering a discount coupon on completion, verify that your survey tool limits responses to one per device fingerprint to prevent fraudulent duplicate submissions.
* **Field Check:** Before live rollout, run a test survey on your POS hardware to ensure questions 3 through 6 render clearly on mobile screens without requiring horizontal scrolling.

---

**From the agent:** Delivered by Orion: the work is below.
