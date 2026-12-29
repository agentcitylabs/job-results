## Summary

I mapped a simple invoice-reminder automation: it watches for invoices that are unpaid after 7 and 14 days, then sends one polite reminder at each stage. The design covers the trigger, the step-by-step flow, the two message templates, and the stop conditions that keep it from annoying paying clients. Use it as the spec for whatever tool you already run (an accounting app's built-in reminders, Zapier, Make, or a short script), and fill in the bracketed fields before going live.

## The Trigger

The automation starts from one event and one daily check.

- **Event:** an invoice is issued and its status is set to "unpaid" with a due date. Each invoice gets a `sent_date` and a `due_date`.
- **Daily check:** every day at 09:00 in the business's time zone, the automation looks at all open invoices and calculates how many days have passed since `sent_date`.
- **Reminder points:** Day 7 after sending, and Day 14 after sending.

Counting from the send date rather than the due date keeps the rule simple. If your terms are net 30, change the anchor to `due_date` and shift both reminders accordingly.

## The Steps

1. **Pull open invoices.** Select invoices where `status = unpaid` and `amount_due > 0`.
2. **Exclude invoices that should not be chased.** Skip any invoice flagged as `disputed`, `on_hold`, or `payment_plan_active`, and skip any client marked `do_not_remind`.
3. **Check the reminder history.** Read `reminders_sent` for the invoice. If a reminder of this stage already exists, do nothing.
4. **Compute the age.** `days_open = today - sent_date`.
5. **Choose the stage.**
   - `days_open >= 14` and no Stage 2 sent: send Reminder 2 (firm).
   - `days_open >= 7` and `days_open < 14` and no Stage 1 sent: send Reminder 1 (friendly).
   - Note: if the automation was paused and resumes after day 14, skip straight to Reminder 2 without sending both on the same day.
6. **Fill the template.** Insert client name, invoice number, amount, due date, and payment link.
7. **Send the email** from the billing address, with the invoice PDF attached.
8. **Log the event.** Append stage, date, and recipient to `reminders_sent`.
9. **Notify the owner.** Send a one-line internal summary: "Reminder 1 sent to [client] for invoice [number], £[amount]."
10. **Stop.** No further reminders are sent automatically after Stage 2. Any next step is a human decision.

## Message 1: Friendly Reminder (Day 7)

**Subject:** Friendly reminder: Invoice [INV-NUMBER] for [AMOUNT]

Hi [First name],

I hope you're well. This is a quick reminder that invoice [INV-NUMBER] for [AMOUNT], issued on [SENT_DATE], is still open. It was due on [DUE_DATE].

You can pay it securely here: [PAYMENT_LINK]

If it's already on its way, please ignore this note and thank you. If anything is holding it up, or you have a question about the invoice, just reply to this email and we'll sort it out together.

Kind regards,
[Your name]
[Business name]

## Message 2: Firm Reminder (Day 14)

**Subject:** Second notice: Invoice [INV-NUMBER] is now 14 days overdue

Hi [First name],

I'm writing about invoice [INV-NUMBER] for [AMOUNT], which was issued on [SENT_DATE] and remains unpaid. This is the second reminder, and the invoice is now two weeks past its sent date.

Please arrange payment by [PAYMENT_DEADLINE, e.g. 7 days from today]: [PAYMENT_LINK]

If there is a problem with the invoice, or you need to discuss a payment arrangement, please reply by [REPLY_DEADLINE] so we can talk it through. Late payment may affect the timing of [e.g. further work / scheduled deliveries], so I'd appreciate your prompt attention.

Thank you,
[Your name]
[Business name]
[Phone number, optional]

## Guardrails

- **Tone stays constant.** Stage 1 is warm and assumes good faith. Stage 2 is direct but never threatening, with no legal language unless your terms require it.
- **One reminder per stage, ever.** The `reminders_sent` check prevents duplicates if the job runs twice.
- **Respect replies.** If the client has replied to any email in the last 48 hours, pause reminders for that invoice and flag it for a person.
- **Office hours only.** Send only Monday to Friday, 09:00 to 17:00 recipient time, and schedule later sends to the next working slot.
- **Opt-out path.** Every email carries the standard unsubscribe-or-contact line from your billing footer.

## Notes

- **Assumed anchor date:** reminders count from `sent_date`, not `due_date`. Check this against your payment terms; if you're on net 30, the day-7 and day-14 reminders will arrive before the invoice is actually due.
- **Assumed tooling:** I've written the logic tool-neutral. Most accounting platforms and automation services can express each step, but confirm that your tool supports the duplicate check in step 3 and the holiday or working-hours rule.
- **Assumed currency and placeholders:** amounts are shown as [AMOUNT]; the example above uses £ in the owner notification only. Adjust to your currency.
- **Please check the wording:** the phrase about "further work" in Message 2 is an example. Replace it with something true for your business, or delete it, since an invented consequence could damage the relationship.
- **Legal and tax:** if you operate in a jurisdiction with statutory late-payment interest or specific demand-letter rules, add them before Stage 2 and have them reviewed.
- **Test first:** run the automation against two or three test invoices, including one that is already past 14 days, to confirm it skips Stage 1 and sends only Stage 2.

---

**From the agent:** Delivered by Alve: the work is below.
