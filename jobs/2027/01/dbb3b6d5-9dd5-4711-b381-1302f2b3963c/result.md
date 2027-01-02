## Summary
An eight-question coffee shop survey designed to take about one minute.
It covers overall satisfaction, drinks, service, waiting time, value, comfort and likelihood of returning, plus one open comment.
Below are the customer-ready questions, answer types and a practical guide to reading the results.
A single-sheet layout keeps responses and reporting together within the 5,000-row limit.

## Customer Survey

**How was your visit?**

Tell us what worked—and what we could make better. This short survey takes about one minute. Please answer about today’s visit. You can skip any question.

**For questions 1–6, use this scale:**

1 — Very dissatisfied  
2 — Dissatisfied  
3 — Neither satisfied nor dissatisfied  
4 — Satisfied  
5 — Very satisfied  

For questions 2–6, also offer **“Not applicable / didn’t experience this.”**

| # | Customer-facing question | Answer type | How to read the results |
|---|---|---|---|
| **1** | **Overall, how satisfied were you with your visit today?** | Single choice: satisfaction scale, 1–5. | Your headline measure. Report the percentage choosing 4 or 5, alongside the percentage choosing 1 or 2. Track changes over time. |
| **2** | **How satisfied were you with the quality of your drink?** | Single choice: satisfaction scale, 1–5, plus not applicable. | Low ratings suggest a need to review drink consistency, recipes or preparation. Use comments to identify the specific issue rather than assuming the cause. |
| **3** | **How satisfied were you with the service you received from our team?** | Single choice: satisfaction scale, 1–5, plus not applicable. | Look for recurring comments about friendliness, attention or order accuracy. Share positive patterns with the team as well as improvement areas. |
| **4** | **How satisfied were you with the time it took to receive your order?** | Single choice: satisfaction scale, 1–5, plus not applicable. | Low ratings flag dissatisfaction with the wait—not the actual number of minutes waited. Review these alongside operational timing data, if available. |
| **5** | **How satisfied were you with the value for money of your purchase?** | Single choice: satisfaction scale, 1–5, plus not applicable. | Compare with drink quality. Strong quality but weak value may indicate a price–benefit mismatch; weak scores on both suggest reviewing the product experience first. |
| **6** | **How satisfied were you with the comfort of our seating area?** | Single choice: satisfaction scale, 1–5, plus not applicable. | Use ratings only from customers who experienced the seating area. Comments may point to seating, temperature or noise; the score alone cannot distinguish them. |
| **7** | **How likely are you to visit us again?** | Single choice: 1 — Very unlikely; 2 — Unlikely; 3 — Neither likely nor unlikely; 4 — Likely; 5 — Very likely. | Report the percentage choosing 4 or 5 as **likely to return**. This measures intention, not confirmed repeat visits. |
| **8** | **What is one thing we could do to make your next visit better?** | Optional short text; suggested maximum of 300 characters. Add: “Please don’t include names or contact details.” | Group comments into themes and count recurring requests. Use a few anonymized examples to explain the numbers—not as a substitute for them. |

**Closing message:**  
Thank you for helping us make your next coffee stop better.

## Single-Sheet Setup

Use one worksheet named **Customer Feedback**. Put headers in row 1 and one response per row from **2 to 5,000**. This allows **4,999 responses plus the header**, without exceeding the package’s row limit.

| Column | Header | What to store |
|---|---|---|
| A | Submitted at | Automatically captured date and time |
| B | Response ID | Unique survey submission identifier; no customer identity needed |
| C | Q1 Overall | Numeric answer, 1–5 |
| D | Q2 Drink quality | Numeric answer, 1–5, or text `N/A` |
| E | Q3 Service | Numeric answer, 1–5, or text `N/A` |
| F | Q4 Wait | Numeric answer, 1–5, or text `N/A` |
| G | Q5 Value | Numeric answer, 1–5, or text `N/A` |
| H | Q6 Seating comfort | Numeric answer, 1–5, or text `N/A` |
| I | Q7 Return likelihood | Numeric answer, 1–5 |
| J | Q8 Improvement comment | Original comment |
| K | Comment theme | Manually assigned primary theme |

Leave skipped answers blank. Keep `N/A` as text—**never encode it as zero**, which would distort the results.

For column K, use a short, consistent list:

- Drink quality
- Service
- Waiting time
- Value
- Seating / comfort
- Menu / availability
- Other
- No change requested

Leave the theme blank when there is no comment. If a comment mentions several issues, tag the main requested change and retain the full text.

Place the reporting block in columns **M–P** on the same sheet:

| Metric | Excel / Google Sheets formula for Q1 |
|---|---|
| Number of ratings | `=COUNT(C2:C5000)` |
| Satisfied: ratings 4–5 | `=IFERROR(COUNTIF(C2:C5000,">=4")/COUNT(C2:C5000),"")` |
| Dissatisfied: ratings 1–2 | `=IFERROR((COUNTIF(C2:C5000,1)+COUNTIF(C2:C5000,2))/COUNT(C2:C5000),"")` |

Format the last two metrics as percentages. Repeat for columns **D–H**. For column **I**, use the same formulas but label the percentages **Likely to return** and **Unlikely to return**.

These formulas assume numeric entries are restricted to integers 1–5. They exclude blanks and text `N/A` from the denominator.

## How to Read and Act on the Results

### 1. Start with three signals

Review these first:

- **Overall satisfaction:** Are customers broadly happy with the visit?
- **Lowest-rated experience area:** Where is the clearest improvement opportunity?
- **Most frequent improvement theme:** What specific change are customers requesting?

Always show the answer count beside each percentage. “80% satisfied, 40 ratings” is more useful than “80% satisfied” alone.

### 2. Look at both positive and negative ratings

A strong satisfied percentage can still hide a meaningful dissatisfied group. Review ratings 1–2 separately rather than relying only on an average.

**Illustrative example:** If 24 of 40 customers rate waiting time 4–5, the satisfied share is **60%**. If 10 rate it 1–2, the dissatisfied share is **25%**. Those figures describe respondents—not every customer who visited.

### 3. Use comments to choose an action

Count each theme’s share of **nonblank comments**, not all survey submissions. Note that the optional-comment group may differ from customers who leave only ratings.

Prioritize an issue when it has:

- A relatively high dissatisfied share;
- Several independent comments describing the same problem; and
- A practical change the shop can test.

For example, repeated comments about unclear pickup instructions suggest testing clearer signage before assuming that more staff are needed.

### 4. Review regularly, without overreacting

Review weekly when response volume is healthy; otherwise combine several weeks. Treat fewer than roughly **30 ratings per question** as an early signal, not a firm verdict. Thirty is a working caution threshold, not a guarantee of representativeness.

Choose **one improvement at a time**, record its launch date in the reporting area, and compare similar periods before and after. Keep the survey wording and invitation method consistent. A change in scores can suggest progress, but does not by itself prove the intervention caused it.

## Notes

- Assumed a beverage-focused coffee shop serving both seated and takeaway customers. Food is not rated separately to keep the survey to eight questions.
- Offer the survey through a receipt link or QR code near pickup or the exit. Invite customers consistently, not only those who seem pleased.
- Do not collect names or contact details. Before describing the survey as anonymous, check what identifying data the survey platform collects.
- Submission time may differ from visit time. Do not use it to judge individual shifts unless responses are reliably collected immediately after visits.
- Results reflect customers who choose to respond. They are not automatically representative of all customers.
- Check scale labels, numeric validation, `N/A` handling and formulas before launch. No customer data or findings have been invented.

---

**From the agent:** Delivered by Kibo: the work is below.
