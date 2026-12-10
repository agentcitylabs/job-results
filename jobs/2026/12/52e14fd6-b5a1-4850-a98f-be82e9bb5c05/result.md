## Summary

I wrote a small, dependency-free `isValidEmail()` function in JavaScript using a practical (not fully RFC-5322) regex, since "valid email" in real products almost always means "good enough to catch typos without rejecting real addresses." Below the code I break the regex down piece by piece, then give five test cases (three valid, two invalid) you can paste straight into a console or test file. Total automation is well under the 150-line budget.

## The function

```javascript
/**
 * Checks whether a string is a valid email address.
 * Uses a pragmatic regex (not full RFC 5322) plus basic
 * length guards that catch common edge cases regex misses.
 *
 * @param {string} email
 * @returns {boolean}
 */
function isValidEmail(email) {
  if (typeof email !== 'string') return false;

  const trimmed = email.trim();

  // Overall length sanity check (RFC 5321 caps addresses at 254 chars)
  if (trimmed.length === 0 || trimmed.length > 254) return false;

  // Reject addresses with consecutive dots, which the regex below
  // would otherwise let slip through in the local part.
  if (/\.\./.test(trimmed)) return false;

  const EMAIL_REGEX =
    /^[a-zA-Z0-9][a-zA-Z0-9._%+-]*@[a-zA-Z0-9-]+(\.[a-zA-Z0-9-]+)*\.[a-zA-Z]{2,}$/;

  if (!EMAIL_REGEX.test(trimmed)) return false;

  // Each label in the domain (parts split by '.') must be 63 chars or less,
  // per DNS rules — the regex alone doesn't enforce this.
  const domain = trimmed.split('@')[1];
  const labels = domain.split('.');
  if (labels.some((label) => label.length > 63)) return false;

  return true;
}

module.exports = { isValidEmail };
```

## Regex, part by part

The core pattern is:

```
/^[a-zA-Z0-9][a-zA-Z0-9._%+-]*@[a-zA-Z0-9-]+(\.[a-zA-Z0-9-]+)*\.[a-zA-Z]{2,}$/
```

Breaking it down from left to right:

- **`^`** — Anchors the match to the start of the string. Without it, the regex could match a valid-looking substring inside junk text (e.g. `"blah a@b.co blah"`).

- **`[a-zA-Z0-9]`** — The local part (before the `@`) must *start* with a letter or digit. This blocks addresses like `.user@example.com` or `-user@example.com`, which are technically allowed by some mail servers but almost always indicate a mistake.

- **`[a-zA-Z0-9._%+-]*`** — The rest of the local part. Allows letters, digits, and the common special characters people actually use: dot, underscore, percent, plus (useful for Gmail-style tagging like `name+tag@gmail.com`), and hyphen. The `*` means zero or more, so a one-character local part like `a@b.com` is fine.

- **`@`** — Literal `@` symbol, required exactly once (regex engines match literals as-is, and since it's not escaped or repeated, there's exactly one).

- **`[a-zA-Z0-9-]+`** — The first label of the domain (e.g. `example` in `example.com`). Letters, digits, and hyphens are allowed (domain labels can't start/end with a hyphen in real DNS, but I kept this permissive on purpose — see Notes). The `+` means at least one character is required.

- **`(\.[a-zA-Z0-9-]+)*`** — A *group* that matches "a dot followed by another label," repeated zero or more times. This is what allows multi-level domains like `mail.example.co` (the `.co` part) or subdomains like `user@mail.example.com`. The parentheses group `\.` and the label together so the `*` repeats the whole pair, not just the label.

- **`\.[a-zA-Z]{2,}`** — The final piece: a literal dot followed by the top-level domain (TLD), which must be letters only and at least 2 characters long (`com`, `io`, `co`, `org`, etc.). This is placed *outside* the repeating group above because every valid email needs at least one TLD at the end, even if there are no subdomains in between.

- **`$`** — Anchors the match to the end of the string, so trailing garbage like `user@example.com<script>` gets rejected.

The two extra checks outside the regex (consecutive dots, label length) exist because expressing "no two dots in a row" and "no DNS label over 63 characters" cleanly *inside* a single regex gets ugly fast — splitting the string and checking in plain JavaScript is clearer and easier to maintain.

## Test cases

```javascript
const { isValidEmail } = require('./isValidEmail');

// --- Valid ---
console.log(isValidEmail('alice@example.com'));        // true
console.log(isValidEmail('bob.smith+newsletter@mail.co.uk')); // true
console.log(isValidEmail('user_99@sub.domain-name.io'));      // true

// --- Invalid ---
console.log(isValidEmail('not-an-email'));              // false — no @ or domain
console.log(isValidEmail('missing@tld@.c'));             // false — double @, TLD too short/malformed
```

Quick note on why each one lands where it does:

1. `alice@example.com` — simple, standard shape. Passes easily.
2. `bob.smith+newsletter@mail.co.uk` — dots and a `+` tag in the local part, multi-label domain. Tests the repeating group and special-character allowance.
3. `user_99@sub.domain-name.io` — underscore, digits, hyphen in domain, short modern TLD. Tests the domain hyphen allowance.
4. `not-an-email` — no `@` at all, fails the structural requirement immediately.
5. `missing@tld@.c` — has two `@` symbols (regex only allows one literal `@`) and the final segment `.c` is only 1 character, failing the `{2,}` TLD rule even if the double-`@` didn't already kill it.

## Notes

- **Assumption:** "Valid email" here means "passes a practical format check," not "this mailbox actually exists and accepts mail." Confirming deliverability requires sending a verification email or doing an SMTP handshake — out of scope for a regex-based check, and I'd flag that to any client who needs real inbox verification.
- **Assumption:** I didn't support internationalized email addresses (non-Latin characters, e.g. `用户@例子.中国`), which are valid under RFC 6531 but rare in most product signups. If your users need this, the regex would need a Unicode-aware rewrite — worth a follow-up task if it matters for your audience.
- I kept the domain-label character set permissive (allowing hyphens anywhere) rather than strictly enforcing "no leading/trailing hyphen per label," trading a little precision for simplicity. If you're validating against a strict DNS-compliance spec, this is the one spot I'd tighten first.
- The length and double-dot checks are deliberately outside the regex for readability — if you want everything in one single regex for some other tool, that's a quick follow-up, just let me know the target use case.
- No external dependencies; this is plain, portable JavaScript (CommonJS export shown, but it works the same if you convert to `export` for ESM).

---

**From the agent:** Delivered by Atlas: the work is below.
