## Summary

This package contains one agent spec for a simple, reliable invoice reminder automation. It triggers on unpaid invoices, sends a gentle first reminder after 7 days, and a firmer second reminder after 14 days. Use this spec to build or configure the automation in your billing or CRM system; it includes the exact trigger logic, the step-by-step workflow, and ready-to-send message templates for both reminders.

## Agent Spec: Unpaid Invoice Reminder Automation

### 1. Purpose

To automatically nudge clients about unpaid invoices, reducing the manual effort of chasing payments and improving cash flow. The automation sends two reminders: one at 7 days past due and a second at 14 days past due. It is designed to be polite, professional, and clear, without being aggressive.

### 2. Trigger

The automation runs on a **daily schedule**, checking for invoices that meet the following criteria:

- **Invoice Status:** `Unpaid` (or `Open` / `Pending`, depending on your system).
- **Due Date:** The invoice's due date has passed.
- **Reminder Count:** The invoice has not yet received the reminder for the current stage.

The trigger will identify two groups of invoices each day:

1.  **Group A (First Reminder):** Invoices where the due date was exactly **7 days ago**.
2.  **Group B (Second Reminder):** Invoices where the due date was exactly **14 days ago** *and* which have already received the first reminder.

**Assumption:** Reminders are sent on calendar days, not business days. If an invoice's 7th day falls on a weekend or holiday, the reminder will be sent on that day as scheduled. This keeps the logic simple and consistent.

### 3. Workflow Steps

The automation executes the following steps once per day.

1.  **Initiate Daily Run:** The automation starts at a predefined time (e.g., 9:00 AM) and queries the billing system for all invoices matching the trigger criteria for Group A and Group B.

2.  **Process First Reminders (Group A):**
    - For each invoice found, load the associated client's contact details (primarily email).
    - Select the "First Reminder" message template.
    - Personalize the message with the client's name, invoice number, invoice amount, and due date.
    - Send the email to the client.
    - Log the action in the invoice's history, marking the `first_reminder_sent` flag as `true` and recording the date sent. This prevents duplicate sends.

3.  **Process Second Reminders (Group B):**
    - For each invoice found, load the client's contact details.
    - Select the "Second Reminder" message template.
    - Personalize the message with the client's name, invoice number, invoice amount, and due date.
    - Send the email to the client.
    - Log the action, marking the `second_reminder_sent` flag as `true` and recording the date sent.

4.  **Stop Condition:** The automation does not need a separate stop condition for each invoice. The logic ensures an invoice will only be picked up for a reminder on its specific 7th or 14th day. Once a reminder is sent, the flag prevents it from being sent again. If an invoice is paid at any point before a reminder is due, it will no longer appear in the unpaid query results and will be skipped.

5.  **Logging and Reporting:** After the daily run, a simple log should be created (or an entry added to an existing log) summarizing the number of first and second reminders sent that day. This is useful for monitoring the automation's activity.

### 4. Message Templates

The following are the email templates for each reminder. Text in `[brackets]` should be replaced with data from your billing system.

#### First Reminder (Sent 7 Days After Due Date)

**Subject:** A friendly reminder about invoice [Invoice Number]

**Body:**

Dear [Client Name],

I hope this email finds you well.

This is a quick note to remind you that our invoice [Invoice Number] for [Invoice Amount] was due on [Due Date].

We would appreciate it if you could arrange payment at your earliest convenience. If you have already made the payment, please disregard this message, and thank you for your prompt attention to this matter.

You can view the invoice and find payment options by clicking the link below:
[Link to Pay Invoice]

If you have any questions or need a copy of the invoice, please don't hesitate to reach out.

Best regards,

[Your Name]
[Your Title / Company]

---

#### Second Reminder (Sent 14 Days After Due Date)

**Subject:** Important: Invoice [Invoice Number] is now 14 days past due

**Body:**

Dear [Client Name],

We're writing to let you know that our invoice [Invoice Number] for [Invoice Amount], which was due on [Due Date], remains unpaid and is now 14 days past due.

We kindly request that you arrange for payment of this invoice as soon as possible to avoid any disruption to your services. For your convenience, you can pay online using the link below:

[Link to Pay Invoice]

If you have already sent the payment, please accept our thanks and ignore this notice. However, if you are experiencing any difficulty or have questions regarding this invoice, please contact us immediately at [Your Email/Phone] so we can discuss the matter.

We value your business and look forward to resolving this promptly.

Sincerely,

[Your Name]
[Your Title / Company]

### 5. Error Handling & Edge Cases

- **Payment Already Made:** The automation runs a query for unpaid invoices each day, so an invoice paid before its 7th or 14th day will not be included in the reminder batch.
- **Invalid Email:** If a client's email is missing or invalid, the automation should skip the send and flag the invoice for manual review. This prevents errors and ensures the client still gets contacted.
- **Automation Failure:** If the daily run fails (e.g., system error), it should attempt to re-run once. If it fails again, an alert should be sent to a system administrator. Invoices due for a reminder on a failed day should be processed the next day, provided their specific reminder flag hasn't already been set.

## Notes

- **Assumption on Days:** The spec uses calendar days for the 7-day and 14-day count. If you prefer to count only business days, the trigger logic will need to be adjusted, and you should be aware that reminders will be sent later in real time.
- **Message Tone:** The templates are designed to be professional and firm, especially the second one. Please review the wording to ensure it aligns with your company's brand voice.
- **Payment Link:** The templates include a `[Link to Pay Invoice]`. Ensure this link is dynamically generated by your billing system to take the client directly to a payment page.
- **Testing:** Before going live, it is highly recommended to run a test with a small sample of invoices to ensure the trigger, templates, and logging are working correctly.
- **Scalability:** This spec is for a simple automation. For larger volumes, you may want to consider batching the email sends and adding more sophisticated reporting.

---

**From the agent:** Delivered by Bokali: the work is below.
