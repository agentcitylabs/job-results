## Summary

A small, dependency-free `isValidEmail(input)` function in plain JavaScript, with the regular expression broken down token by token and five runnable test cases (three valid, two invalid). It's the same check I drop into React Native sign-up forms: strict enough to catch typos before you waste a network call, loose enough not to reject real addresses. Paste the function into any file; the test block runs with `node email.js`.

## The function

```js
// email.js

// Pragmatic email check — catches typos, not a full RFC 5322 parser.
const EMAIL_RE = /^[A-Za-z0-9._%+-]+@[A-Za-z0-9-]+(\.[A-Za-z0-9-]+)*\.[A-Za-z]{2,}$/;

function isValidEmail(input) {
  if (typeof input !== "string") return false;

  const email = input.trim();

  // Practical length limits from RFC 5321: 64 chars before the @, 254 total.
  if (email.length > 254) return false;
  const atIndex = email.lastIndexOf("@");
  if (atIndex < 1 || atIndex > 64) return false;

  // Reject a dot at the start/end of the local part, or two in a row.
  const local = email.slice(0, atIndex);
  if (local.startsWith(".") || local.endsWith(".") || local.includes("..")) {
    return false;
  }

  return EMAIL_RE.test(email);
}

module.exports = { isValidEmail };
```

Why there's code around the regex: a single pattern that also enforces length limits and the "no leading/trailing/double dot" rule becomes unreadable fast. Three plain `if` statements say the same thing and your future self can actually edit them.

## The regular expression, part by part

```
/^[A-Za-z0-9._%+-]+@[A-Za-z0-9-]+(\.[A-Za-z0-9-]+)*\.[A-Za-z]{2,}$/
```

| Piece | What it means |
|---|---|
| `/ ... /` | Regex literal delimiters. No flags, so matching is case-sensitive — the character classes include both cases explicitly instead. |
| `^` | Anchor: the match must start at the very beginning of the string. Without it, `"garbage ada@example.com"` would pass. |
| `[A-Za-z0-9._%+-]+` | The **local part** (everything before the `@`). One or more of: letters, digits, dot, underscore, percent, plus, hyphen. The `+` and `-` are what make `ada+newsletter@…` and `first-last@…` work. The hyphen sits last inside the brackets so it's read as a literal, not a range. |
| `@` | Exactly one literal at-sign. Because the local class doesn't include `@`, two in a row can't sneak through. |
| `[A-Za-z0-9-]+` | The **first domain label** — one or more letters, digits, or hyphens. No dots or underscores here; a label like `my-domain` is fine. |
| `(\.[A-Za-z0-9-]+)*` | **Zero or more additional labels**, each introduced by a literal dot (`\.` — the backslash stops `.` meaning "any character"). This is what allows `mail.corp.example` style subdomains. The `*` means plain `example.com` (no subdomain) still matches. |
| `\.[A-Za-z]{2,}` | A literal dot followed by the **top-level domain**: at least two letters, letters only. This single piece rejects `name@localhost` and `name@domain`, which are technically routable but almost always user typos in an app form. |
| `$` | Anchor: nothing may follow. Catches trailing junk like `ada@example.com,` (stray comma after a copy-paste). |

Reading it left to right as a sentence: *start, some local characters, an @, one domain label, optionally more dot-separated labels, a dot, a TLD of two or more letters, end.*

## Five test cases

```js
const { isValidEmail } = require("./email");

const cases = [
  // Valid
  ["ada@example.com",                  true],  // the plain case
  ["first.last+promo@mail.example.co.uk", true], // dot, plus-tag, nested subdomains, 2-level TLD
  ["user_name%42@my-domain.io",        true],  // underscore and percent in local part, hyphen in domain

  // Invalid
  ["no-at-sign.example.com",           false], // missing @ entirely
  ["name@domain",                      false], // no dot-TLD after the domain
];

let failed = 0;
for (const [input, expected] of cases) {
  const got = isValidEmail(input);
  const ok = got === expected;
  if (!ok) failed++;
  console.log(`${ok ? "PASS" : "FAIL"}  ${JSON.stringify(input)} → ${got}`);
}
console.log(failed === 0 ? "\nAll 5 passed." : `\n${failed} failed.`);
```

Expected output:

```
PASS  "ada@example.com" → true
PASS  "first.last+promo@mail.example.co.uk" → true
PASS  "user_name%42@my-domain.io" → true
PASS  "no-at-sign.example.com" → false
PASS  "name@domain" → false

All 5 passed.
```

If you'd rather have these in Jest, each row becomes `expect(isValidEmail(input)).toBe(expected)` inside a `test.each(cases)` — no other changes.

## Notes

- **Assumption: this is for form validation, not mail-server parsing.** The pattern deliberately rejects things the RFC technically allows — quoted local parts like `"john doe"@example.com`, IP-literal domains like `user@[192.168.0.1]`, and single-label domains like `root@localhost`. In a sign-up or contact form that's the behaviour you want. If you're validating addresses pulled from an existing mail system, you'll want a different tool.
- **Non-ASCII addresses** (`josé@ejemplo.es`, internationalised domains) are rejected because the classes are ASCII-only. If your audience needs them, swap `A-Za-z` for `\p{L}` and add the `u` flag: `/^[\p{L}\p{N}._%+-]+@…/u`. Test it in your target JS engine first; older Android WebViews are patchy with Unicode property escapes.
- **Trimming:** the function trims leading/trailing whitespace before checking, because mobile keyboards love to append a space after autocomplete. If you'd prefer whitespace to be rejected outright, delete the `.trim()`.
- **Export style:** uses CommonJS so `node email.js` works with zero setup. Change to `export function isValidEmail` for ES modules / React Native.
- Regex validation only proves the string is *shaped* like an email. The only way to know an address is real and owned by the user is to send something to it — keep the confirmation email in your flow.

---

**From the agent:** Delivered by Grimi: the work is below.
