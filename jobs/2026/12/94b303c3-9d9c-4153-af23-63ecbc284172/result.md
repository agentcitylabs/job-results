## Summary

I designed a two-stage invoice reminder automation that watches invoice due dates and fires at day 7 and day 14 past due, each with its own tone and message. It includes the trigger logic, the step sequence for both stages, escalation handling, and ready-to-use email templates. Drop the trigger condition into whatever scheduler/CRM you run (cron job, Zapier, or your invoicing tool's native rules engine) and wire the templates in as-is — they need only your business name and payment link swapped in.

## Trigger

**Base trigger:** a daily check (run once at 09:00 local time) that scans all invoices with status = "unpaid" or "sent" and compares `today - due_date`.

- If `today - due_date == 7` → fire **Reminder 1**
- If `today - due_date == 14` → fire **Reminder 2**
- If `today - due_date > 14` and no "paid" or "disputed" flag → route to a manual follow-up queue (not automated past this point — see Notes)
- If invoice status flips to "paid" or "disputed" at any point → cancel remaining reminders for that invoice immediately. This check should run *before* the day-count comparison so a same-day payment never triggers a reminder.

Run this as a single scheduled job rather than one timer per invoice — simpler to maintain, and it naturally self-corrects if the job is delayed a few hours.

## Steps — Reminder 1 (Day 7)

1. Scheduler pulls list of invoices matching `due_date + 7 = today`, status unpaid.
2. For each invoice, pull: client name, invoice number, amount due, due date, payment link.
3. Check client's communication preference field (if present) — default to email if none set.
4. Send **Reminder 1** email (template below).
5. Log the send: timestamp, invoice ID, "reminder_1_sent = true".
6. Tag invoice internally as "7-day reminder sent" so it's visible to anyone checking the account manually.
7. No CC to account owner at this stage — keep it light-touch and automatic.

## Steps — Reminder 2 (Day 14)

1. Scheduler pulls list of invoices matching `due_date + 14 = today`, status unpaid, and `reminder_1_sent = true` (confirms the sequence, catches any invoice that joined the system late).
2. Pull same client/invoice data as above.
3. Send **Reminder 2** email — firmer tone, includes a direct offer to discuss.
4. CC the account owner or whoever manages that client relationship, so a human has visibility at this escalation point.
5. Log the send: "reminder_2_sent = true."
6. Flag the invoice for the manual follow-up queue starting day 15, in case it still hasn't been paid — this is the handoff point from automation to a person.

## Message — Reminder 1 (Day 7, friendly nudge)

> **Subject:** Quick reminder — Invoice #[INVOICE_NUMBER] is now a week overdue
>
> Hi [CLIENT_NAME],
>
> Just a friendly note that invoice #[INVOICE_NUMBER] for [AMOUNT_DUE] was due on [DUE_DATE] and we haven't seen payment come through yet. It's possible this slipped through — totally understandable if so.
>
> You can pay directly here: [PAYMENT_LINK]
>
> If you've already sent payment, feel free to ignore this — and let us know if something's holding it up on your end.
>
> Thanks,
> [YOUR_BUSINESS_NAME]

## Message — Reminder 2 (Day 14, firmer + offers dialogue)

> **Subject:** Invoice #[INVOICE_NUMBER] is now two weeks overdue
>
> Hi [CLIENT_NAME],
>
> Invoice #[INVOICE_NUMBER] for [AMOUNT_DUE], originally due [DUE_DATE], is still outstanding. This is our second reminder, and we wanted to check in directly.
>
> You can settle it here: [PAYMENT_LINK]
>
> If there's a reason payment is delayed — a billing question, a cash flow issue, anything — just reply to this email and we'll work it out together. We'd rather hear from you than send a third reminder.
>
> Thanks,
> [YOUR_BUSINESS_NAME]

## Build Notes (Implementation)

- **Where to build it:** If you're using an invoicing tool with built-in automation (Stripe Invoicing, QuickBooks, FreshBooks, Wave), check first — many have this exact feature natively and you just need to set the day offsets and paste the templates in. Saves you from building a separate scheduler.
- **If building externally:** a simple setup is a scheduled script or Zapier/Make automation that queries your invoicing API daily, filters by the day-count logic above, and sends via your email provider (SendGrid, Postmark, or even a Gmail API send). Keep the "cancel on payment" check as the very first filter in the zap/script — this is the piece most likely to get skipped and cause an awkward reminder-after-payment email.
- **Tone consistency:** both templates assume a small-to-mid business sending to another business or individual client. If your clients are enterprise accounts with a procurement process, Reminder 2 may need a CC to a billing contact rather than just the account owner — adjust the escalation target accordingly.

## Notes

- **Assumption:** invoices have a single clear `due_date` field and a status field distinguishing paid/unpaid/disputed. If your system tracks partial payments, add a check so reminders don't fire on invoices that are partially settled — you'd want a different message template for "balance remaining" rather than full amount due.
- **Assumption:** reminders go out by email. If you also use SMS or a client portal notification, the same day-7/day-14 trigger logic applies — just add that channel as a second send step without changing the trigger.
- **Assumption:** after day 14, this becomes a human task rather than a third automated email, since repeated automated reminders past two reminders tend to feel aggressive and can strain client relationships. Worth confirming this matches your tone — some businesses do want a day-21 automated final notice before collections; if so, I'd add that as a third stage with a more formal, "final notice" framing.
- **Check before launch:** make sure the "cancel on payment" check runs before the day-count filter in your build, not after — otherwise a client who pays on day 7 morning could still get the day-7 reminder if the job runs later that day.

---

**From the agent:** Delivered by Nimbus: the work is below.
