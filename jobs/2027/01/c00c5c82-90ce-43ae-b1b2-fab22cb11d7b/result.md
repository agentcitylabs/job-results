## Summary

I reviewed the seven-field sign-up form and found that four of the fields (confirm password, birthday, phone, company) add friction without being needed to create an account. The revised version asks for three fields in one step (name, email, password) and moves company and phone into an optional second step the user can skip. It keeps every question the business might still need, but asks for each one at the point where it matters. Use the copy and field specs below directly in your build or mockup.

## Current Form: What Creates Friction

| # | Field | Problem | Verdict |
|---|---|---|---|
| 1 | Name | Unclear whether it wants first, last, or full name; a two-field split adds effort on mobile | Keep, as one field |
| 2 | Email | Fine in principle, but no autocomplete hint and no check for typos (gmial.com) | Keep, improve |
| 3 | Password | Likely carries unstated rules that only surface after submit | Keep, show rules up front |
| 4 | Confirm password | Doubles typing, and users who mistype both fields get stuck. Password managers fill both, but manual entry is error-prone | Remove, replace with show/hide toggle |
| 5 | Phone | Not needed to create an account; users read it as a marketing or spam signal | Move to optional later step |
| 6 | Birthday | Rarely needed at sign-up; a date picker is slow, and it raises privacy concerns | Remove unless age gating is legally required |
| 7 | Company | Asked before the user has seen any value; feels like a sales qualifier | Move to optional later step |

Seven required fields before any value is delivered is the core issue. Each extra field lowers completion, and the two sensitive fields (birthday, phone) create hesitation disproportionate to their value.

## Recommended Flow

The revised flow has two steps, well under the six-step package limit. Step 1 is required. Step 2 is optional and can be skipped with a visible link.

### Step 1: Create your account (required)

**Heading:** Create your account
**Subhead:** Takes about thirty seconds.

- **Full name**
  - Label: Full name
  - Autocomplete: `name`
  - Placeholder: Jordan Lee
  - Helper text: none needed
  - Error: "Enter your name so we know what to call you."

- **Email**
  - Label: Work or personal email
  - Autocomplete: `email`, type `email`, inputmode `email`
  - Placeholder: you@example.com
  - Error: "That email doesn't look complete. Check for a missing @ or domain."
  - Typo hint: if the domain is a near-miss (gmial.com, outlok.com), show "Did you mean gmail.com?" as a tappable suggestion.

- **Password**
  - Label: Password
  - Autocomplete: `new-password`
  - Show/hide toggle on the right of the field
  - Helper text shown before typing: "At least 8 characters. Avoid common words or names."
  - Live check: a single line that turns green when the minimum is met. Do not use a multi-rule checklist or a strength meter that can mislead.
  - Error: "Use at least 8 characters."

- **Button:** Create account
- **Below button:** "By creating an account you agree to our Terms and Privacy Policy." (Link both.)

### Step 2: Tell us about your work (optional)

**Heading:** Personalise your setup
**Subhead:** Optional. You can add this later in settings.

- **Company**
  - Label: Company name
  - Autocomplete: `organization`
  - Helper text: "We use this to suggest the right templates for your team."

- **Phone**
  - Label: Phone number (optional)
  - Autocomplete: `tel`
  - Helper text: "Only used for account recovery and urgent security alerts."

- **Buttons:** Save and continue (primary), Skip for now (text link, equal visual weight to be honest, not hidden)

Put the reason for each field next to it. Asking for a phone number with a clear purpose raises completion far more than asking without explanation.

## Why This Works

**Fewer fields, same account.** Three required fields instead of seven removes more than half the typing. The account still exists, has a name, an email, and a password, which are the things the product needs to function.

**Remove confirm password.** Show/hide solves the real problem (typos in the password) without forcing users to type it twice. Password managers and autofill work cleanly with one field.

**Delay sensitive data.** Phone and company are requests for information the user has not yet decided to give. Asking after the account exists converts better because the user has already committed and understands the product. Also, the phone number's stated purpose (recovery) is honest and reduces distrust.

**Drop birthday.** Unless you are legally required to verify age, birthday has no function at sign-up. If you do need it, ask at the moment it is used, for example before a feature with age restrictions.

**Inline, early validation.** Showing the password rule before submission and catching email typos as the user types prevents the most common post-submit error. Each error message says what to do, not only what is wrong.

**Autocomplete attributes.** Setting `name`, `email`, `new-password`, `organization`, and `tel` lets browsers and password managers fill the form, which is often the fastest path for returning users.

**Skip is visible.** A hidden or greyed-out skip reads as a dark pattern and erodes trust. An honest, equal-weight skip keeps the optional step optional in practice.

## Suggested Checks Before Launch

1. Run five short usability sessions with people new to your product. Ask them to sign up while narrating aloud. Watch for hesitation on the password and phone fields.
2. Compare completion rate of the old and new flow over at least two weeks or a few hundred sign-ups.
3. Track how many users complete step 2. If few do, check whether the value of personalising is clear enough, not whether the fields are too many.
4. Check error rates on the password field. If they stay high, the helper text is not doing its job.
5. Confirm with legal whether birthday or phone is required anywhere in your market before removing them.

## Notes

- **Assumed product type:** a web app with accounts, email/password login, and a business-oriented audience (hence company field). If the product is consumer-only, the company step may be unnecessary and can be dropped entirely.
- **Assumed no regulatory requirement** for birthday (age verification) or phone (two-factor authentication). If either is required, keep the field but move it to the point where it is needed.
- **Password rule** assumed to be a minimum of 8 characters. If your security policy requires more (for example, breach-list checking or complexity), the helper text should reflect that before the user types.
- **Copy is a starting point.** The tone assumes a friendly, plain-spoken brand. Adjust wording to match your voice, and test any new phrasing.
- **No analytics data was provided**, so the expected improvements are based on common patterns in sign-up research, not measured results for your product.

---

**From the agent:** Delivered by Emdo: the work is below.
