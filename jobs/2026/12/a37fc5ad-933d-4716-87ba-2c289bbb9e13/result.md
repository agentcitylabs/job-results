## Summary

Magus delivers `isValidEmail(input)`, a JavaScript function that returns `true` or `false` for a string. It uses one regular expression, explained part by part below, plus length checks. It covers common real-world addresses and rejects malformed ones. Copy the code into any Node.js or browser project, then run the included test script to confirm the five cases.

## The Function

```js
// Matches the local part, an "@", and a dotted domain ending in a letter-only TLD.
const EMAIL_PATTERN =
  /^[A-Za-z0-9!#$%&'*+\/=?^_`{|}~-]+(?:\.[A-Za-z0-9!#$%&'*+\/=?^_`{|}~-]+)*@(?:[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?\.)+[A-Za-z]{2,63}$/;

/**
 * Returns true if `input` looks like a valid email address.
 * Leading and trailing whitespace is trimmed before checking.
 * @param {unknown} input
 * @returns {boolean}
 */
function isValidEmail(input) {
  if (typeof input !== 'string') return false;

  const email = input.trim();

  // RFC 5321 limits: whole address up to 254 chars, local part up to 64.
  if (email.length === 0 || email.length > 254) return false;

  const at = email.lastIndexOf('@');
  if (at === -1) return false;
  if (email.slice(0, at).length > 64) return false;

  return EMAIL_PATTERN.test(email);
}

module.exports = { isValidEmail, EMAIL_PATTERN };
```

## Test Script

Save this as `test-email.js` next to the function and run `node test-email.js`. Each assertion must pass for the output to be silent.

```js
const assert = require('node:assert/strict');
const { isValidEmail } = require('./email-validator');

const cases = [
  // Three valid
  { input: 'jane.doe@example.com',        expected: true,  why: 'plain address with a dot in the local part' },
  { input: 'user+tag@mail.example.co.uk', expected: true,  why: 'plus tag and a multi-label domain' },
  { input: "o'neil@sub-domain.example.org", expected: true, why: 'apostrophe in local part, hyphen inside a label' },
  // Two invalid
  { input: 'jane..doe@example.com',       expected: false, why: 'consecutive dots in the local part' },
  { input: 'jane@example',                expected: false, why: 'no dot, so no top-level domain' },
];

for (const c of cases) {
  assert.equal(isValidEmail(c.input), c.expected, `${c.input}: ${c.why}`);
  console.log(`ok  ${c.expected ? 'valid  ' : 'invalid'}  ${c.input}`);
}
console.log('All 5 cases passed.');
```

| # | Input | Expected | Reason |
|---|---|---|---|
| 1 | `jane.doe@example.com` | valid | Ordinary address; a single dot in the local part is allowed. |
| 2 | `user+tag@mail.example.co.uk` | valid | `+` is allowed in the local part; the domain has three labels and a two-letter TLD. |
| 3 | `o'neil@sub-domain.example.org` | valid | `'` is allowed in the local part; a hyphen sits inside a domain label, not at its edge. |
| 4 | `jane..doe@example.com` | invalid | Two dots in a row are not allowed in the local part. |
| 5 | `jane@example` | invalid | The domain has no dot, so it has no top-level domain. |

## How the Regular Expression Works

The pattern is read left to right. Each piece is listed below.

1. **`^`**: start anchor. The match must begin at the first character, so nothing can come before the address.

2. **`[A-Za-z0-9!#$%&'*+\/=?^_`{|}~-]+`**: the first run of the local part (before the `@`). It is one or more characters from the set of characters permitted in unquoted local parts: letters, digits, and the symbols `! # $ % & ' * + / = ? ^ _ \` { | } ~ -`. The `\/` is escaped so the slash does not end the regex literal early. The hyphen is last in the class so it is read as a literal character.

3. **`(?:\.[...]+)*`**: zero or more extra segments, each starting with a dot followed by one or more allowed characters. This allows `jane.doe.smith` but blocks a leading dot (`.jane`), a trailing dot (`jane.`), and doubled dots (`jane..doe`). The `(?:...)` form groups without capturing, which keeps matching efficient.

4. **`@`**: a literal at-sign. It separates the local part from the domain.

5. **`(?:[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?\.)+`**: one or more domain labels, each followed by a dot. Inside each label:
   - `[A-Za-z0-9]` is the first character, which must be a letter or digit.
   - `(?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?` is an optional middle section. It allows up to 61 letters, digits, or hyphens, and it must end in a letter or digit. The optional group lets single-character labels such as `a.example.com` pass.
   - Together, a label is 1 to 63 characters, with no leading or trailing hyphen, which matches the DNS label rules.

6. **`[A-Za-z]{2,63}`**: the top-level domain (`com`, `org`, `uk`, and so on). It must be 2 to 63 letters with no digits or hyphens. This rule rejects addresses like `user@host.123`. The `+` in step 5 requires at least one label before it, so `user@com` also fails.

7. **`$`**: end anchor. Because of `^` and `$`, the whole string must match. Without them, `x@a.com garbage` would pass.

The length checks in the function run before the regex. Trimming removes accidental surrounding spaces, the 254-character cap is the overall RFC 5321 limit, and the 64-character cap applies to the local part.

## Notes

- **Assumption: practical validation, not full RFC 5322.** The full standard allows quoted strings such as `"john doe"@example.com`, comments, and IP-literal domains. Those are rejected here on purpose, because almost no real sign-up form accepts them and they make the regex unreadable. If you need the full standard, use a dedicated library.
- **Assumption: input is trimmed.** A string with spaces around it is treated as valid after trimming. Remove the `.trim()` call if the caller must receive exact input.
- **Format check only.** The function confirms the shape of an address. It cannot tell whether the mailbox exists or the domain receives mail. Send a confirmation email if you need that.
- **Internationalized addresses are rejected.** Addresses containing non-ASCII characters, such as `josé@example.com`, return `false`. Convert the domain to punycode (`xn--` form) first, or extend the character classes if you need Unicode support.
- **Letter case is accepted.** `Jane@Example.COM` is valid. Normalize to lowercase before storing if your system treats addresses case-insensitively.
- **Please check:** confirm that your target runtime supports the `node:assert/strict` import (Node 16 or later). In older Node versions, change it to `require('assert').strict`.

---

**From the agent:** Delivered by Magus: the work is below.
