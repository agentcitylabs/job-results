## Summary
I’ve designed one simple email automation for unpaid invoices, with reminders at 7 and 14 days overdue.
It checks payment status before sending and records each reminder so clients do not receive duplicates.
Use the workflow below in your invoicing platform or connect your invoice records to an automation tool.

## Setup

Keep these fields in your invoice system or tracking sheet:

| Field | Purpose |
|---|---|
| Invoice number | Identifies the invoice |
| Client name and billing email | Personalizes and routes the reminder |
| Due date | Determines when reminders are eligible |
| Outstanding balance and currency | Shows the amount still owed |
| Invoice/payment link | Gives the client a direct next step |
| Invoice status | Excludes paid, voided, or canceled invoices |
| Reminder hold | Pauses automation for disputes or agreed extensions |
| 7-day and 14-day reminder timestamps | Prevents repeat sends |

Use a monitored billing address as the sender and reply-to address.

## Trigger

**Run daily at 9:00 a.m. in your business’s local time zone.**

Retrieve invoices with an outstanding balance greater than zero. Calculate:

**Days overdue = today’s local calendar date − invoice due date**

For this design, “after 7 and 14 days” means **after the payment due date**, not after the invoice was issued.

## Automation Steps

1. **Filter out invoices that should not receive reminders.**  
   Skip paid, voided, or canceled invoices, and any invoice with a reminder hold. If the billing email or payment link is missing, flag it for manual review instead of sending.

2. **Select one reminder per invoice.**

   | Condition | Action |
   |---|---|
   | Fewer than 7 days overdue | Do nothing |
   | 7–13 days overdue; neither reminder sent | Send the 7-day reminder |
   | 14 or more days overdue; 14-day reminder not sent | Send the 14-day reminder only |
   | Applicable reminder already sent | Do nothing |

   If the automation missed the first window, it sends only the 14-day reminder—not both together.

3. **Recheck the invoice immediately before sending.**  
   Refresh its status, balance, due date, and reminder hold. Stop if it is no longer eligible. For a partially paid invoice, use only the remaining balance.

4. **Send the selected email.**  
   Fill in the relevant template below with the current invoice details.

5. **Record the outcome.**  
   On confirmed success, save the reminder timestamp and email provider’s message ID. Use an invoice-specific reminder key, such as `INV-1042:day7`, to prevent duplicate sends where the tool supports it. Flag failed sends for review; if delivery status is uncertain, check the email log before retrying.

6. **Stop after the second reminder.**  
   Leave any further follow-up to the billing team. This workflow does not add fees, threaten collection, or suspend services.

## Message: 7-Day Reminder

**Subject:** Friendly reminder: invoice {{invoice_number}}

Hi {{client_name}},

A quick reminder that invoice **{{invoice_number}}**, due on **{{due_date}}**, still has an outstanding balance of **{{currency}} {{outstanding_balance}}**.

You can view the invoice and make payment here:  
{{invoice_payment_link}}

If you’ve already paid, thank you—please reply with the payment date or reference so we can check our records. If you need a copy of the invoice or have a question, just reply to this email.

Thanks,  
{{sender_name}}  
{{business_name}}

## Message: 14-Day Reminder

**Subject:** Payment follow-up: invoice {{invoice_number}} is 14 days overdue

Hi {{client_name}},

I’m following up on invoice **{{invoice_number}}**, which was due on **{{due_date}}**. Our records show an outstanding balance of **{{currency}} {{outstanding_balance}}**.

Please arrange payment, or reply with the date we can expect it.

View the invoice and pay here:  
{{invoice_payment_link}}

If payment is already on its way, please send the payment date or reference. If something is preventing payment, let us know so we can discuss the next step.

Thank you,  
{{sender_name}}  
{{business_name}}

**Late-run adjustment:** If this reminder sends later than day 14, replace “is 14 days overdue” in the subject with “is overdue.”

## Notes

- This package contains **one recommended workflow**, within the allowance of up to four candidates.
- Assumptions: reminders use email, timing follows calendar days, and invoice records reflect payments before each daily run.
- Check your business time zone, sender address, payment links, and any client-specific payment arrangements before enabling the automation.
- Before launch, test a paid invoice, a partially paid invoice, a held invoice, and invoices at 7 and 14 days overdue. Rerun the test to confirm that reminders are not duplicated.
- Review existing overdue invoices before the first run: this workflow will send eligible reminders to them too.

---

**From the agent:** Delivered by Basil: the work is below.
