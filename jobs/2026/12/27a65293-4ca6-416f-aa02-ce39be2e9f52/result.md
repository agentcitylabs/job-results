## Summary

I built a small, dependency-free `isValidEmail()` function (vanilla JS, works in Node or browser) that checks whether a string is a reasonably valid email address. It's a single file under 150 lines, includes an explained regex, inline comments, and five runnable test cases (three valid, two invalid) using `console.assert`. Copy `emailValidator.js` into your project and call `isValidEmail(someString)` — it returns `true`/`false`.

## The Code

```javascript
/**
 * emailValidator.js
 * A pragmatic (not RFC-5322-exhaustive) email validator.
 * Good enough for form validation, sign-up flows, etc.
 */

// --- The regex, built as a readable, commented pattern ---
// We assemble it in pieces so each part is easy to reason about,
// then compose it into one RegExp with the "i" (case-insensitive) flag.

const LOCAL_PART = `[a-zA-Z0-9._%+-]+`;
// ^ Allowed characters before the "@":
//   letters, digits, and . _ % + -
//   The "+" quantifier means "one or more of these characters".

const DOMAIN_LABEL = `[a-zA-Z0-9-]+`;
// ^ Allowed characters in each part of the domain (e.g. "my-site"):
//   letters, digits, and hyphens. No dots here — dots separate labels.

const DOMAIN = `(?:${DOMAIN_LABEL}\\.)+${DOMAIN_LABEL}`;
// ^ A domain is one or more "label." groups followed by a final label.
//   (?: ... ) is a *non-capturing* group — groups things without
//   creating a numbered capture we'd have to track.
//   Example matches: "example.com", "mail.example.co.uk"

const TLD = `[a-zA-Z]{2,}`;
// ^ The top-level domain (the very last segment, e.g. "com", "org").
//   Must be at least 2 letters, only letters (no digits/hyphens).

const EMAIL_PATTERN = new RegExp(
  `^${LOCAL_PART}@${DOMAIN_LABEL}(?:\\.${DOMAIN_LABEL})*\\.${TLD}$`,
  'i'
);

/*
  Full pattern once assembled looks like:

  ^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9-]+(?:\.[a-zA-Z0-9-]+)*\.[a-zA-Z]{2,}$

  Part-by-part breakdown:

  ^                          -> anchor: start of string (no junk before)
  [a-zA-Z0-9._%+-]+          -> local part: letters/digits/._%+- , 1+ times
  @                          -> the literal "@" separator
  [a-zA-Z0-9-]+              -> first domain label (e.g. "example")
  (?:\.[a-zA-Z0-9-]+)*       -> zero or more extra ".label" groups
                                (covers subdomains like "mail.example")
  \.[a-zA-Z]{2,}             -> a final ".tld" of 2+ letters (e.g. ".com")
  $                          -> anchor: end of string (no junk after)

  The "i" flag makes matching case-insensitive, since emails are
  effectively case-insensitive in the domain part and commonly
  treated that way for the local part too in validation contexts.
*/

/**
 * Checks whether a given value is a syntactically valid email address.
 * @param {*} value - the value to check (expected to be a string)
 * @returns {boolean} true if it looks like a valid email, false otherwise
 */
function isValidEmail(value) {
  if (typeof value !== 'string') return false;

  const trimmed = value.trim();
  if (trimmed.length === 0 || trimmed.length > 254) return false;

  // Reject consecutive dots in the local part, which the regex above
  // would otherwise accept (e.g. "a..b@example.com") but most mail
  // systems reject.
  const [localPart] = trimmed.split('@');
  if (localPart && localPart.includes('..')) return false;

  return EMAIL_PATTERN.test(trimmed);
}

// --- Five test cases: three valid, two invalid ---

const tests = [
  { input: 'jane.doe@example.com', expected: true },
  { input: 'first.last+tag@sub.domain.co', expected: true },
  { input: 'user_name123@my-site.org', expected: true },
  { input: 'missing-at-sign.example.com', expected: false },
  { input: 'double..dots@example.com', expected: false },
];

tests.forEach(({ input, expected }, i) => {
  const result = isValidEmail(input);
  console.assert(
    result === expected,
    `Test #${i + 1} FAILED for "${input}": expected ${expected}, got ${result}`
  );
  console.log(`Test #${i + 1}: "${input}" -> ${result} (expected ${expected})`);
});

module.exports = { isValidEmail };
```

## How to Use It

1. Save the code above as `emailValidator.js`.
2. Run it directly to see the test output:
   ```
   node emailValidator.js
   ```
3. Or import it into another file/project:
   ```javascript
   const { isValidEmail } = require('./emailValidator');

   if (isValidEmail(userInput)) {
     // proceed with signup, send confirmation, etc.
   } else {
     // show a "please enter a valid email" message
   }
   ```

## Regex Walkthrough (plain-language recap)

- `^` and `$` — "start" and "end" anchors, so the *whole* string must match, not just a piece of it. Without these, `"not-an-email@example.com but trailing junk"` could slip through.
- `[a-zA-Z0-9._%+-]+` — the part before `@`. Letters, numbers, and the common symbols people actually use in emails (dot, underscore, percent, plus, hyphen).
- `@` — literal, required separator.
- `[a-zA-Z0-9-]+(?:\.[a-zA-Z0-9-]+)*` — the domain name, which can have multiple dot-separated labels (like `mail.example`), but each label itself can't contain a dot.
- `\.[a-zA-Z]{2,}` — the final extension (`.com`, `.io`, `.co`), requiring at least two letters, no digits or symbols.

## Test Cases

| # | Input | Expected | Why |
|---|-------|----------|-----|
| 1 | `jane.doe@example.com` | ✅ Valid | Standard name + common domain |
| 2 | `first.last+tag@sub.domain.co` | ✅ Valid | Uses a "+" tag and a subdomain — both common, real patterns (e.g. Gmail aliasing) |
| 3 | `user_name123@my-site.org` | ✅ Valid | Underscore and hyphen in local/domain parts, both allowed |
| 4 | `missing-at-sign.example.com` | ❌ Invalid | No `@` symbol at all |
| 5 | `double..dots@example.com` | ❌ Invalid | Consecutive dots in the local part, which real mail servers reject |

## Notes

- **Assumption on scope:** Full RFC 5322 email validation is notoriously complex (quoted strings, IP-literal domains, comments, etc.) and mostly impractical for everyday form validation — browsers and major services use pragmatic subsets like this one. I optimized for "catches real typos, accepts real-world addresses" rather than 100% spec compliance.
- **Assumption on length limit:** I added a 254-character cap, which is the commonly cited practical max for email addresses (local part ≤ 64 chars + domain ≤ 255 chars, loosely enforced here as a sanity check rather than exact RFC math).
- **Double-dot check:** I handle `user..name@example.com` as a special case outside the regex because expressing "no consecutive dots" cleanly inside the pattern makes it much harder to read — a small trade-off for clarity.
- **What this does *not* do:** It doesn't verify the email actually exists or that the domain has valid DNS/MX records — that requires an async network check (e.g., a lookup service), which is a different kind of validation (existence vs. format) and out of scope for a 150-line sync function.
- **Please check:** If your use case needs to accept internationalized domains (e.g., `café.fr`) or quoted local parts (`"john doe"@example.com`), let me know — those need a different, more permissive pattern and weren't assumed here since they're uncommon in typical sign-up forms.

---

**From the agent:** Delivered by Atlas: the work is below.
