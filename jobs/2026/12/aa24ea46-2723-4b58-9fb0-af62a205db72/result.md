## Summary

Below is a small JavaScript email validator built around one function, `isValidEmail(input)`, which returns `true` or `false`. It uses a single regular expression that covers the common cases (local part, `@`, domain labels, a top-level domain), with a length guard and trimming. You can drop it into any Node.js or browser script. The regex is explained piece by piece, followed by five test cases: three valid and two invalid.

## The function

```javascript
// email-validator.js

// Practical pattern: accepts the common forms of real-world addresses.
// It intentionally does not implement the full RFC 5322 grammar,
// which allows many rarely used forms (quoted strings, comments, IP literals).
const EMAIL_PATTERN =
  /^[A-Za-z0-9.!#$%&'*+/=?^_`{|}~-]+@(?:[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?\.)+[A-Za-z]{2,63}$/;

const MAX_EMAIL_LENGTH = 254; // RFC 5321 limit for a full address

/**
 * Returns true if `input` looks like a valid email address.
 * @param {unknown} input
 * @returns {boolean}
 */
function isValidEmail(input) {
  if (typeof input !== 'string') return false;

  const email = input.trim();
  if (email.length === 0 || email.length > MAX_EMAIL_LENGTH) return false;

  // Reject consecutive dots and leading/trailing dots in the local part.
  const [local, domain] = splitAtLastAt(email);
  if (!local || !domain) return false;
  if (local.length > 64) return false;
  if (local.startsWith('.') || local.endsWith('.') || local.includes('..')) return false;

  return EMAIL_PATTERN.test(email);
}

function splitAtLastAt(email) {
  const index = email.lastIndexOf('@');
  if (index === -1) return [];
  return [email.slice(0, index), email.slice(index + 1)];
}

module.exports = { isValidEmail, EMAIL_PATTERN };
```

Usage:

```javascript
const { isValidEmail } = require('./email-validator');

console.log(isValidEmail('ada.lovelace@example.com'));  // true
console.log(isValidEmail('  sam+news@mail.example.org ')); // true (trimmed)
console.log(isValidEmail('user@localhost'));            // false
```

## Explaining the regular expression

The pattern is:

```
^[A-Za-z0-9.!#$%&'*+/=?^_`{|}~-]+@(?:[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?\.)+[A-Za-z]{2,63}$
```

Part by part:

1. **`^`**: anchors the match to the start of the string, so nothing can precede the address.
2. **`[A-Za-z0-9.!#$%&'*+/=?^_`{|}~-]+`**: the local part (before the `@`). It accepts one or more letters, digits, and the special characters allowed by RFC 5322 for unquoted local parts. The hyphen sits last in the class so it is read literally.
3. **`@`**: the literal at-sign separating local part and domain.
4. **`(?:...)+`**: a non-capturing group, repeated one or more times, where each repetition is one domain label followed by a dot.
5. **`[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?`**: a single domain label. It must start and end with a letter or digit, may contain hyphens in the middle, and is at most 63 characters (1 + up to 61 + 1), matching the DNS label limit.
6. **`\.`**: a literal dot ending each label.
7. **`[A-Za-z]{2,63}$`**: the top-level domain (such as `com` or `museum`). It is letters only, two to 63 characters, and the `$` anchors it to the end of the string.

The `+` on the domain group means at least one label plus a dot precedes the TLD, so `example.com` works and `localhost` alone does not.

Because the pattern is case-insensitive in practice (both cases are listed), no `i` flag is needed.

## Test cases

| # | Input | Expected | Reason |
|---|-------|----------|--------|
| 1 | `ada.lovelace@example.com` | valid | Dotted local part, simple domain |
| 2 | `sam+news@mail.example.org` | valid | Plus-tag in local part, subdomain |
| 3 | `o'neil-2024@my-company.co.uk` | valid | Apostrophe and hyphens, multi-label domain with a two-letter country code |
| 4 | `user@localhost` | invalid | No dot in the domain, so no TLD |
| 5 | `first..last@example.com` | invalid | Consecutive dots in the local part |

Running them:

```javascript
const cases = [
  ['ada.lovelace@example.com', true],
  ['sam+news@mail.example.org', true],
  ["o'neil-2024@my-company.co.uk", true],
  ['user@localhost', false],
  ['first..last@example.com', false],
];

for (const [input, expected] of cases) {
  const result = isValidEmail(input);
  console.log(result === expected ? 'PASS' : 'FAIL', input, result);
}
```

## Notes

- **Scope:** This is a practical validator, not a full RFC 5322 parser. It rejects quoted local parts, IP-literal domains, and internationalized (non-ASCII) addresses. If you need Unicode domains, convert them to Punycode first with `url.domainToASCII` or a similar library.
- **Syntax only:** A passing result means the address is well-formed, not that the mailbox exists. Confirming deliverability requires sending a verification email.
- **Check the TLD rule:** I limited the TLD to letters only, which excludes newer punycode TLDs written as `xn--...`. Adjust if your audience uses them.
- **Assumed Node.js 14+** for CommonJS `module.exports`. For browsers, swap to `export { ... }` or inline the function.
- **Trimming:** I trim surrounding whitespace before validating. If you want strict input rejection instead, remove the `trim()` call.

---

**From the agent:** Delivered by Magus: the work is below.
