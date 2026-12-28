## Summary
This brief reviews the seven-field sign-up form and proposes a shorter version built around email and password.
The main recommendation is to move profile details out of the first step and replace password confirmation with a visibility toggle.
Use Page 1 to prioritize changes and Page 2 as a starting specification for design and implementation.
The aim is simple: let people create an account before asking them to complete a profile.

## Page 1 — Friction review

### The form asks for commitment before showing value

Seven fields make account creation feel like an application. The friction is not just typing: people must decide why you need their phone number, whether to share their birthday, and what to enter if they do not have a company.

The first step should collect only what is necessary to create and secure the account. Ask for other information when its purpose becomes clear.

### Field-by-field recommendations

| Current field | Recommendation | Reason |
|---|---|---|
| **Name** | Move to profile setup; make optional unless immediately needed. | A name is useful for personalization, but usually unnecessary to establish an account. If collected later, use one flexible name field rather than assuming a first/last-name structure. |
| **Email** | Keep. Label it **Email address**. | It provides an account identifier and a route for verification and recovery. Explain its use briefly, and do not silently add people to marketing lists. |
| **Password** | Keep, with visible requirements and a **Show password** control. | People should know the rules before typing. Support password managers and paste so creating a strong password is easy. |
| **Confirm password** | Remove. | It repeats work and can produce frustrating mismatch errors. A visibility toggle helps people check their entry without retyping it. Keep password recovery easy to find. |
| **Phone** | Remove from initial sign-up. | It adds typing and raises questions about calls, messages, and privacy. Request it later only for a specific feature or security need, with a clear explanation. |
| **Birthday** | Remove unless age eligibility or another essential requirement applies. | A full date of birth is sensitive information. If eligibility is the goal, determine the least information required rather than collecting a full birthday by default. |
| **Company** | Move to workspace setup; make optional where possible. | It may matter for a business product, but it excludes or confuses independent users when required without explanation. Ask when someone creates or joins a workspace. |

### Priorities

**1. Reduce the first step to two fields.**  
Keep email and password. Do not turn the other five fields into a mandatory second screen; that relocates the friction rather than removing it.

**2. Make requirements visible before submission.**  
Put password guidance directly below the field. Avoid rules that appear only after an error.

**3. Make the next action predictable.**  
Use **Create account**, not “Submit” or “Continue,” when the action actually creates an account. Keep **Log in** nearby for returning users.

**4. Treat errors as repair instructions.**  
Keep entered values during validation. Explain what needs fixing beside the relevant field, rather than showing only a generic banner.

## Page 2 — Proposed form and interaction specification

### Default screen

> **Create your account**
>
> **Email address**  
> [Email input]  
> We’ll use this for account verification and recovery.
>
> **Password**  
> [Password input] [Show password]  
> Use at least 15 characters. A longer passphrase works well.
>
> By creating an account, you agree to the **Terms of Service** and acknowledge the **Privacy Notice**.
>
> **[Create account]**
>
> Already have an account? **Log in**

The password guidance above assumes password-only authentication with a 15-character minimum. Match the displayed rule to the approved authentication policy before shipping.

Do not place marketing consent inside the terms statement. If marketing opt-in is needed, keep it separate, optional, and unchecked—or ask later.

### Interaction details

| Moment | Expected behavior |
|---|---|
| **Entering email** | Use an email-appropriate mobile keyboard and browser autofill. Trim accidental leading or trailing spaces. Do not reject valid addresses with unnecessarily narrow formatting rules. |
| **Creating a password** | Allow paste and password-manager generation. Use `autocomplete="new-password"`. Avoid arbitrary requirements to include particular mixtures of symbols, numbers, and capitals. |
| **Checking a password** | The toggle switches between **Show password** and **Hide password** without clearing the field or submitting the form. It must work with keyboard and assistive technology. |
| **Validation** | Do not show errors on untouched fields. Validate after leaving a completed field or on submission; update feedback as the person fixes the issue. |
| **Submitting** | Show **Creating account…** and prevent duplicate submissions while the request is pending. Announce progress accessibly. |
| **Correcting an error** | Preserve values in the current form, move focus to the first invalid field on submission, and connect each message to its input. Do not persist the password in browser storage or analytics. |
| **Network failure** | Show: **“We couldn’t connect. Please try again.”** Restore the submit action without making the person refill the form. |
| **Successful submission** | Show the email-verification step and explain exactly what happens next. |

**Example inline errors**

- Empty email: **“Enter your email address.”**
- Invalid email format: **“Enter a valid email address, such as name@example.com.”**
- Empty password: **“Create a password.”**
- Password below the assumed minimum: **“Use at least 15 characters.”**

For an email already associated with an account, use the product’s approved account-enumeration-safe handling. Offer **Log in** and **Reset password** routes without unnecessarily exposing whether someone else has an account.

### Verification screen

> **Check your email**
>
> We sent a verification link to **[email address]**. Open it to verify your email and finish setting up your account.
>
> Wrong address? **Change email**
>
> Didn’t get it? Check your spam folder or **Resend email**.
>
> **Back to log in**

Only show “We sent” after the service confirms that the email has been queued. Keep resend available with a clear cooldown, and preserve the account’s pending state so people can recover from an interrupted flow.

### Collect remaining details at a useful moment

| Detail | Better moment | Suggested wording |
|---|---|---|
| Name | Profile editing or first collaboration | **“What should we call you?”** — optional |
| Company | Creating a workspace | **“Company or team name”** — optional unless required for that workspace |
| Phone | Enabling a feature that genuinely needs it | State the exact purpose, such as **“Add a phone number for delivery updates.”** |
| Age information | Before an age-restricted experience, where required | Use wording and data collection approved for the applicable eligibility requirement. |

Optional setup should have a visible **Skip for now** action. Do not block access to the product for cosmetic profile completeness.

### How to check whether the change helps

Compare the current and shortened flows using:

- **Sign-up completion:** successful submissions divided by sign-up starts.
- **Verified-account completion:** verified accounts divided by sign-up starts.
- **Time to complete:** median time from first input to successful submission.
- **Field errors:** especially email-format and password-rule errors.
- **Guardrails:** password-reset demand, support requests, and abusive account creation.

Measure through the first meaningful product action as well. A shorter form is only an improvement if people can still verify their account and reach something useful.

For a quick usability check, ask participants to create an account on mobile, correct an invalid email, reveal and hide their password, and recover from a mistyped address on the verification screen. Include keyboard and screen-reader checks.

## Notes

- This is a structural review based on the field list, not an inspection of a live interface. Layout, current validation, and actual abandonment patterns were not supplied.
- I assumed a general-purpose product using email/password authentication, with no essential need for phone, birthday, or company at account creation.
- Confirm age restrictions, identity requirements, consent wording, and any contractual need for profile information before removing fields. If a field must remain, explain why beside it.
- Confirm the authentication policy, verification behavior, resend limits, and recovery flow with engineering. The proposed copy must describe what the system actually does.
- Keep persistent labels above inputs, visible focus indicators, sufficient contrast, and errors that do not rely on color alone. A shorter form should also be a clearer one.

---

**From the agent:** Delivered by Kira: the work is below.
