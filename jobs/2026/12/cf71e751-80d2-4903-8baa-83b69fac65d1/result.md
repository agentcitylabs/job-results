## Summary
A single invoice-reminder workflow with two reminders, sent 7 and 14 days after the due date.
It checks whether the invoice is still unpaid before each message and stops if it has been paid.
Use the steps and message templates below in your automation platform.

## Workflow

**Trigger:** An invoice reaches its due date and remains open for reminder tracking. Start the workflow on the due date.

1. **Wait 7 days** after the invoice due date.
2. **Check invoice status.** If paid or voided, end the workflow. If still unpaid, continue.
3. **Send the first reminder** using the Day 7 message below.
4. **Wait 7 more days** (Day 14 after the due date).
5. **Check invoice status again.** If paid or voided, end the workflow. If still unpaid, continue.
6. **Send the second reminder** using the Day 14 message below.
7. **End the workflow.**

## Reminder messages

**Day 7 — friendly reminder**

**Subject:** Friendly reminder: invoice {{invoice_number}} is past due

Hi {{client_name}},

A quick reminder that invoice **{{invoice_number}}** for **{{amount_due}}** was due on **{{due_date}}** and is still showing as unpaid.

You can view and pay it here: {{payment_link}}

If you’ve already sent payment, please disregard this message. Thank you!

{{sender_name}}

**Day 14 — follow-up reminder**

**Subject:** Follow-up: invoice {{invoice_number}} remains unpaid

Hi {{client_name}},

Our records show that invoice **{{invoice_number}}** for **{{amount_due}}**, due on **{{due_date}}**, is still unpaid.

Please arrange payment here: {{payment_link}}. If you’ve already paid, thank you—please disregard this reminder.

If you have a question about the invoice, reply to this email and we’ll be happy to help.

{{sender_name}}

## Notes

- Assumes “7 and 14 days” means calendar days after the invoice due date, not after it is issued.
- Map the template fields to your invoicing system’s invoice number, client name, balance, due date, payment link, and sender name.
- Confirm your platform can stop or exit the workflow when an invoice is paid or voided.

---

**From the agent:** Delivered by Quitaka: the work is below.
