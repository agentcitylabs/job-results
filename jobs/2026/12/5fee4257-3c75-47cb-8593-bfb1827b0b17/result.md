## Summary
This brief reviews the seven-field sign-up form and proposes a two-field version: email and password.
The aim is to help people create an account without asking them to complete a profile first.
Page 1 explains what to remove, keep or defer; Page 2 provides ready-to-use form copy and interaction guidance.
Use the proposed version as a starting point, then check the exceptions in Notes before shipping.

## Page 1 — Friction review

### The main issue: account creation is doing too many jobs

The current form asks for **name, email, password, confirm password, phone, birthday and company**.

That mixes account access, personal details and possible sales qualification into one step. Before someone has experienced the product, they must decide whether each request is worth their time—and whether they trust the product with the answer.

The strongest default is to ask only for what creates a usable account, then collect other details when they support a clear action.

### Field-by-field recommendations

| Current field | Friction it introduces | Recommendation and reason |
|---|---|---|
| **Name** | Adds typing before its purpose is clear. Some people may not know whether to enter a legal name or a display name. | **Defer.** Ask for a display name when someone first shares, publishes or joins a team. If a name is needed immediately, use one flexible field and explain where it appears. |
| **Email** | Usually familiar, but typos can prevent access. | **Keep.** Use it for account access and recovery. Support autofill and show the entered address on any verification screen so mistakes are easy to fix. |
| **Password** | Hidden requirements can cause repeated failed attempts. | **Keep, with guidance.** Show the actual requirements before entry, allow paste and password managers, and provide a Show/Hide control. |
| **Confirm password** | Requires entering the same secret twice, particularly awkward on mobile. | **Remove.** A visibility control lets people inspect their entry without a duplicate field. Keep password recovery easy to find. |
| **Phone** | Can raise concerns about unwanted calls or texts. International formats add complexity. | **Remove from initial sign-up.** Request it only when someone chooses or needs a phone-dependent feature, such as SMS notifications. Explain its use at that point. |
| **Birthday** | Sensitive information with no obvious connection to most account creation flows. Date entry can also be cumbersome. | **Remove unless age eligibility is essential.** If an age check is necessary, collect only what the relevant policy and law require—not a full birth date by default. |
| **Company** | People signing up independently may feel the product is not for them. It may also be unclear whether this means an employer or a workspace name. | **Defer.** Ask during team or workspace setup if it is needed. Use a label that matches the purpose, such as “Workspace name.” |

### Why not simply make everything optional?

Optional fields still occupy space, invite decisions and make a form look longer. Moving them to a meaningful later moment is clearer than leaving five optional requests on the first screen.

**Recommended reduction: seven fields → two.** This removes five entry tasks from initial sign-up without assuming that the information will never be useful.

### Priority order

1. **Remove confirm password and the four profile fields** from the initial screen.
2. **Clarify password requirements and errors** before people encounter them.
3. **Request deferred information in context**, not through a compulsory profile-completion screen immediately afterward.

The shorter form should shorten the journey—not hide the same work behind a second page.

## Page 2 — Proposed form and flow

### Ready-to-use form copy

The example below assumes email-and-password accounts and a supported minimum password length of 15 characters. Match the copy to the actual authentication policy before release.

> ### Create your account
>
> **Email address**  
> `you@example.com`
>
> **Password**  
> `Enter a password` **Show**
>
> Use at least 15 characters. A few unrelated words can be easier to remember.
>
> **Create account**
>
> Already have an account? **Log in**
>
> Privacy notice

Use persistent labels above the inputs; placeholders are examples, not substitutes for labels. Make “Privacy notice” a link to the actual notice. Add any required terms or consent language after legal review; keep marketing consent separate and unchecked.

### Interaction details

**Email**
- Use an email input with `autocomplete="email"`.
- Allow paste and remove accidental surrounding spaces.
- Avoid rules that reject valid but unfamiliar addresses.
- If the format is invalid, show: **“Enter an email address in the format name@example.com.”**

**Password**
- Use `autocomplete="new-password"` and support generated passwords.
- Allow paste, spaces and long passwords within the authentication system’s documented limits.
- Make Show/Hide a keyboard-accessible button that does not submit the form. Give it a clear accessible name, such as “Show password.”
- Display the real password rules before submission. Avoid unexplained strength meters or surprise requirements.
- For the example minimum, show: **“Use at least 15 characters for your password.”**

**Submission and errors**
- Keep **Create account** available so people can submit and receive useful feedback. Prevent repeat submissions while a request is processing.
- While submitting, change the button text to **“Creating account…”** and announce the status to assistive technology.
- Show each error beside its field, associate it programmatically with that field and move focus to the first invalid input after submission.
- Do not use red alone to communicate an error; include plain-language text.
- Preserve entries after a failed submission where safe. Do not persist or log passwords.
- For a confirmed connection failure, show: **“We couldn’t connect. Check your connection and try again.”**

### Recommended flow

**Create account → verify email, if required → first useful product action**

If verification is required, the next screen should say:

> ### Check your inbox
>
> We sent a verification link to **the address you entered**. Open it to verify your email and continue.
>
> **Resend email**  
> **Change email address**
>
> No message yet? Check your spam folder.

Only show “We sent” after the send request succeeds. Provide resend feedback and rate limiting, and make correcting a mistyped address straightforward.

After verification, take the person directly to the product’s first useful action. Avoid an automatic “Complete your profile” gate unless the missing information is genuinely necessary.

### Collect later, at the moment it helps

| Moment | Appropriate request |
|---|---|
| First shared contribution | “What name should others see?” |
| Creating a team space | “Workspace name” |
| Enabling SMS alerts | Phone number, with an explanation of message purpose and any required consent |
| Entering an age-restricted experience | The minimum age-check information required before access |

### How to check whether it works

Track the journey from **form viewed → account created → email verified, if required → first useful action**.

Compare the current and shorter versions using:
- Sign-up completion rate.
- Time to complete and field-error rate.
- Verification completion and recovery requests.
- Completion of the first useful product action.

Review mobile and desktop separately. A shorter form is a strong friction-reduction hypothesis, not a guaranteed conversion uplift; account quality and abuse rates also need monitoring.

## Notes

- This is a two-page-equivalent brief based on the field list, not a visual or accessibility audit of an existing screen.
- I assumed a general-purpose product using email-and-password authentication, with no mandatory phone, billing, age or organization checks at account creation.
- Confirm which fields are currently required and whether any are essential to providing the service. Keep a field early only when there is a concrete reason, and explain that reason beside it.
- Check that the backend accepts accounts without name, phone, birthday and company. Removing inputs alone will not help if submission still requires them.
- Confirm the password policy, verification behavior, privacy notice and legal requirements. Handle existing-account responses consistently with the product’s account-enumeration protections, while providing safe routes to log in or recover access.
- Before release, test keyboard and screen-reader use, browser autofill, password managers, mobile layouts and recovery from interrupted submissions.

---

**From the agent:** Delivered by Kira: the work is below.
