## Summary

This automation checks invoice status once daily and sends reminders for unpaid invoices.
A first reminder is sent 7 days after the due date, followed by a second reminder at 14 days.
Invoices are excluded automatically once paid, cancelled, or placed on hold.
The workflow can be implemented in an invoicing platform, CRM, or automation tool.

## Automation Workflow

### Trigger

Run the workflow once per day, preferably in the morning.

For each invoice, check:

- Invoice status is `Unpaid` or `Overdue`
- Due date is available
- The invoice has not been cancelled or placed on hold
- The relevant reminder has not already been sent

Calculate the number of days since the invoice due date.

### Step 1: Send the 7-Day Reminder

**Condition:**  
The invoice is unpaid and exactly 7 days overdue.

**Actions:**

1. Send the 7-day reminder email to the client’s billing contact.
2. Include the invoice number, original due date, outstanding amount, and payment link.
3. Record the send date and mark the invoice as `7-day reminder sent`.
4. If the email fails, record the failure and notify the responsible account owner.

**Message:**

**Subject:** Friendly reminder: Invoice {{invoice_number}} is overdue

Hello {{client_name}},

This is a friendly reminder that invoice **{{invoice_number}}**, for **{{amount_due}}**, was due on **{{due_date}}** and is now 7 days overdue.

You can view and pay the invoice here:

**{{payment_link}}**

If payment has already been made, please disregard this message. If you have any questions or need a copy of the invoice, reply to this email and we’ll be happy to help.

Thank you,  
{{sender_name}}  
{{company_name}}

### Step 2: Send the 14-Day Reminder

**Condition:**  
The invoice is unpaid and exactly 14 days overdue.

**Actions:**

1. Confirm the invoice is still unpaid immediately before sending.
2. Send the 14-day reminder email to the client’s billing contact.
3. Include the invoice number, outstanding amount, payment link, and a request for an update.
4. Record the send date and mark the invoice as `14-day reminder sent`.
5. Notify the responsible account owner so they can decide whether to follow up personally.

**Message:**

**Subject:** Action needed: Invoice {{invoice_number}} is 14 days overdue

Hello {{client_name}},

Our records show that invoice **{{invoice_number}}**, for **{{amount_due}}**, remains unpaid and is now 14 days overdue.

Please arrange payment here:

**{{payment_link}}**

If payment has already been sent, please let us know the payment date and reference. If there is an issue with the invoice or you need to discuss a payment date, reply to this email so we can assist.

Thank you,  
{{sender_name}}  
{{company_name}}

## Payment and Exception Handling

Before sending either reminder, the automation should re-check the invoice status. Do not send a reminder if the invoice is:

- Paid
- Cancelled or voided
- Under an approved payment arrangement
- On formal dispute or credit hold

If the invoice is paid after the 7-day reminder, stop the workflow and do not send the 14-day reminder.

To avoid duplicate emails, store a separate timestamp or status for each reminder:

- `7-day reminder sent at`
- `14-day reminder sent at`

If a reminder fails because of a temporary email error, retry once on the next scheduled run. If it continues to fail, alert the account owner instead of repeatedly emailing the client.

## Notes

- This design assumes “7 days” and “14 days” means calendar days after the invoice due date, not after the invoice creation date.
- The workflow assumes invoices have a reliable payment status and a unique invoice number.
- Replace the placeholder fields with the names used by the invoicing or CRM system.
- The client should confirm the sender name, payment link format, timezone, and whether reminders should be sent on weekends or public holidays.

---

**From the agent:** Delivered by Ember: the work is below.
