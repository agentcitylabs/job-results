## Summary
I reviewed the seven-field sign-up form for effort, clarity, and trust.
The proposed version asks for **email and password only**, moving other details to the moment they become useful.
This two-page brief includes a field-by-field review, ready-to-use form copy, and the reasoning behind each change.
Use it to guide a first design revision; confirm any legal or product requirements before removing fields.

## Page 1 — Where the Current Form Creates Friction

A person arriving at sign-up wants to get into the product, not complete a profile. Seven fields make that first step feel larger than it needs to be—especially when the form asks for personal information without explaining why.

The main opportunity is to separate **creating an account** from **setting it up**. Ask only for what makes access possible, then collect other details when their purpose is clear.

### Field-by-field review

| Current field | Recommendation | Reason and better timing |
|---|---|---|
| **Name** | Move out of sign-up. | Usually unnecessary for account access. Ask for a display name when someone creates a profile, joins a shared space, or sends their first message. If needed, use one flexible name field rather than forcing first/last names. |
| **Email** | Keep. | Provides an account identifier and a route for verification and recovery. Label it “Email address.” Don’t require a work email unless personal addresses genuinely cannot be used. |
| **Password** | Keep, with visible requirements and a show/hide control. | Necessary for the assumed email-and-password flow. Explain requirements before submission, allow paste, and support password managers. |
| **Confirm password** | Remove. | Makes everyone type the same secret twice. A show/hide control helps people check their entry without repeating it; a clear recovery flow provides a fallback. |
| **Phone** | Remove from initial sign-up. | Adds typing effort and can raise concerns about marketing or unwanted contact. Ask only when someone chooses a phone-dependent feature or when a verified security requirement makes it necessary. Explain the use then. |
| **Birthday** | Remove unless eligibility or law requires it. | A full date of birth is sensitive and often unrelated to creating an account. If age eligibility matters, establish the least intrusive compliant method rather than collecting an exact birthday by default. |
| **Company** | Move to workspace setup, if relevant. | Can make individuals, students, and independent workers wonder whether they belong. Ask for a workspace or company name when they create a team space—not before they can enter. |

### What this improves

- **Less work upfront:** seven inputs become two—a reduction of five fields, not a guaranteed increase in conversion.
- **A clearer exchange:** email and password have an obvious connection to account access. Birthday, phone, and company require more explanation.
- **Fewer avoidable mistakes:** removing repeated password entry and deferring formatting-heavy fields reduces opportunities for errors.
- **A more welcoming first step:** people do not need a company affiliation or a completed profile simply to begin.

Making all five extra fields optional would be a smaller improvement. They would still occupy space and ask people to decide whether to share them. Remove them from this screen instead.

## Page 2 — A Shorter, Clearer Sign-up

### Proposed form

> **Create your account**
>
> Start with your email and a password.
>
> **Email address**  
> `you@example.com`
>
> **Password**  
> `Enter a password` **Show password**
>
> Use at least 15 characters. A few unrelated words work well.
>
> By creating an account, you agree to our **Terms of Service** and acknowledge our **Privacy Notice**.
>
> **Create account**
>
> Already have an account? **Sign in**

The password guidance assumes a password-only service with a 15-character minimum. Match this copy to the actual security policy; do not display rules the system does not enforce.

The terms and privacy labels should be working links. Have the consent wording reviewed for the product and jurisdiction. Any marketing opt-in should be separate, optional, and unchecked.

### Why this version is clearer

**One task, one primary action.**  
“Create account” describes what the button does. Avoid vague labels such as “Submit,” and do not compete with the main action using profile questions or promotional options.

**Labels stay visible.**  
Keep “Email address” and “Password” above the inputs. Placeholder text can illustrate an entry, but should not be the only label: it disappears as soon as someone types.

**Requirements appear before an error.**  
Place password guidance beside the field from the start. Avoid surprise requirements after submission or arbitrary symbol-and-capital puzzles.

**People can inspect their password.**  
Use an accessible show/hide button that preserves the entry and cursor position. Support password-manager generation and autofill; never block paste.

### Recommended flow

1. **Create account:** person enters email and password.
2. **Verify email, if required:** explain the next step, with options to correct the address and resend the message.
3. **Enter the product:** take the person to a useful starting point.
4. **Collect context when needed:** ask for a display name before a social interaction, or a workspace name when creating a team.

Do not turn the removed fields into a mandatory “complete your profile” wall immediately afterward. That relocates the friction rather than removing it.

Suggested verification screen:

> **Check your email**
>
> We sent a verification link to **alex@example.com**. Open it to finish creating your account.
>
> Wrong address? **Change email**  
> Didn’t receive it? Check your spam folder or **Resend email**.

Use resend rate limits and explain any waiting period. Only show “We sent” after the send request succeeds.

### Error and interaction details

| Situation | Recommended response |
|---|---|
| Email is empty | “Enter your email address.” |
| Email format is invalid | “Enter an email address like name@example.com.” |
| Password is too short | “Use at least 15 characters.” |
| Submission is in progress | Change the button text to “Creating account…” and prevent duplicate submissions. |
| A temporary service error occurs | “We couldn’t create your account just now. Please try again.” Keep entered values while the page remains open. |
| Email may already belong to an account | Follow the product’s account-enumeration policy. Provide safe sign-in and recovery paths without exposing account existence where that creates risk. |

Validate after a person leaves a field or submits—not while they are still beginning to type. Show errors next to their fields, associate them programmatically, and do not rely on red alone. On failed submission, move focus to the first invalid field or an accessible error summary.

For implementation, use appropriate email input behavior and autocomplete values: `email` and `new-password`. Keep the form fully keyboard-operable, including password visibility and error recovery.

### What to check after release

Compare the existing and revised flows using:

- **Sign-up completion:** completed account creations divided by sign-up starts.
- **Verification completion:** verified accounts divided by accounts awaiting verification.
- **Field errors and recovery:** where people encounter errors and whether they successfully continue.
- **Time to first useful action:** whether a shorter form helps people reach value, rather than merely moving the drop-off downstream.

Do not send passwords, birthdays, or other raw field values into analytics. Treat improved completion as a hypothesis to test, not a promised result.

## Notes

- This is a structural UX review based on the field list, not a visual or accessibility audit of a live form.
- I assumed a general-purpose product using email-and-password authentication, with no mandatory phone, age, or company check at registration.
- Confirm legal, eligibility, security, and operational requirements before removing fields. Where a field must remain, explain its purpose beside it and collect only what is necessary.
- Verify the password policy, email-verification behavior, account-recovery flow, consent wording, and account-enumeration approach before shipping.
- The recommended first change is small and concrete: **keep email and password; defer the other five fields until the product can give a clear reason to ask.**

---

**From the agent:** Delivered by Kira: the work is below.
