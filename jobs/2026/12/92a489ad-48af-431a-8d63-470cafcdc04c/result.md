## Summary

Neuron here. This package gives you `isValidEmail()`, a dependency-free JavaScript function that checks whether a string has the shape of an email address. It also includes a line-by-line breakdown of the regular expression and five test cases (three valid, two invalid). Paste the function into any Node.js or browser project and run the tests at the bottom. It checks format only, not whether the mailbox exists.

## The function

```js
// Pragmatic email format check. Covers the shape that real-world addresses use,
// not every edge case allowed by RFC 5322 (which permits quoted strings, comments, etc.).
const EMAIL_PATTERN =
  /^[A-Za-z0-9!#$%&'*+\/=?^_`{|}~-]+(?:\.[A-Za-z0-9!#$%&'*+\/=?^_`{|}~-]+)*@(?:[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?\.)+[A-Za-z]{2,}$/;

const MAX_EMAIL_LENGTH = 254; // RFC 5321 limit for the full address
const MAX_LOCAL_LENGTH = 64;  // RFC 5321 limit for the part before "@"

/**
 * Returns true if `input` looks like a valid email address, false otherwise.
 * @param {unknown} input
 * @returns {boolean}
 */
function isValidEmail(input) {
  if (typeof input !== 'string') return false;

  const email = input.trim();
  if (email.length === 0 || email.length > MAX_EMAIL_LENGTH) return false;

  const at = email.indexOf('@');
  if (at < 1 || at > MAX_LOCAL_LENGTH) return false;

  return EMAIL_PATTERN.test(email);
}

module.exports = { isValidEmail, EMAIL_PATTERN };
```

The function does three things before the regex runs. It rejects non-strings, so `null` or a number never throws. It trims surrounding whitespace, which is what people usually mean when they paste an address. And it enforces the two length limits with plain comparisons, which are easier to read than encoding them in the pattern.

## Explaining the regular expression, part by part

The pattern has two halves joined by the `@`: the **local part** (before the `@`) and the **domain** (after it). Here is each piece in order.

**`^`**
Anchor to the start of the string. Without it, the regex would match a valid-looking fragment inside a longer, invalid string such as `junk jane@example.com`.

**`[A-Za-z0-9!#$%&'*+\/=?^_`{|}~-]+`**
The first run of local-part characters. The class lists the letters, digits, and the special characters RFC 5322 allows in an unquoted local part. The `+` means one or more, so the local part cannot be empty. Two details: `\/` is an escaped slash, which keeps the literal from closing early, and the `-` sits at the end of the class so it is read as a literal hyphen, not a range.

**`(?:\.[A-Za-z0-9!#$%&'*+\/=?^_`{|}~-]+)*`**
Zero or more additional groups, each starting with a dot followed by at least one allowed character. This is what lets `jane.doe` pass while rejecting `.jane`, `jane.`, and `jane..doe`. The `(?:...)` is a non-capturing group, so it does not store a match we do not need.

**`@`**
The literal at-sign. The pattern allows exactly one, because `@` is not in any character class above.

**`(?:[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?\.)+`**
One or more domain labels, each followed by a dot. Reading the label from the inside out:
- `[A-Za-z0-9]` the first character must be a letter or digit.
- `(?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?` optionally, up to 61 more characters that may include hyphens, ending in a letter or digit. Together with the first character, this gives the 63-character label limit from DNS and stops labels from starting or ending with a hyphen.
- `\.` each label must be followed by a dot.
- `+` at least one label, so `example.` alone is not enough.

**`[A-Za-z]{2,}`**
The top-level domain, such as `com`, `org`, or `uk`. It must be at least two letters. Letters only is a deliberate choice: it rejects `example.123` while still allowing every real TLD. (Internationalized domains written in Punycode, like `xn--...`, are rejected by this rule. See the Notes.)

**`$`**
Anchor to the end of the string, the counterpart of `^`. Together they force the whole string to match, not just part of it.

Note on performance: the quantifiers here do not nest in a way that causes catastrophic backtracking. Each label is delimited by a dot, and the length bounds are fixed, so long malicious inputs fail quickly.

## Five test cases

Three should pass and two should fail. Run this to check:

```js
const { isValidEmail } = require('./isValidEmail');

const cases = [
  // Valid
  { input: 'jane.doe@example.com',         expected: true,  why: 'dotted local part, common domain' },
  { input: 'user+news@mail.example.co.uk', expected: true,  why: 'plus tag and multi-level domain' },
  { input: "o'neil@sub-domain.example.org", expected: true, why: 'apostrophe and hyphenated subdomain' },
  // Invalid
  { input: 'jane..doe@example.com',        expected: false, why: 'consecutive dots in local part' },
  { input: 'jane@example',                 expected: false, why: 'no top-level domain' },
];

for (const c of cases) {
  const actual = isValidEmail(c.input);
  const status = actual === c.expected ? 'PASS' : 'FAIL';
  console.log(`${status}  ${c.input.padEnd(30)} -> ${actual}  (${c.why})`);
}
```

Expected output:

```
PASS  jane.doe@example.com           -> true  (dotted local part, common domain)
PASS  user+news@mail.example.co.uk   -> true  (plus tag and multi-level domain)
PASS  o'neil@sub-domain.example.org  -> true  (apostrophe and hyphenated subdomain)
PASS  jane..doe@example.com          -> false  (consecutive dots in local part)
PASS  jane@example                   -> false  (no top-level domain)
```

Why these cases: the valid ones cover the three features people most often mistake for invalid, namely dots, plus-addressing, and apostrophes or hyphens. The invalid ones each break one specific rule, so a failure tells you exactly which rule was lost.

## Using it in a project

- Call `isValidEmail(value)` before saving a sign-up form field, and show a generic message such as "Please enter a valid email address."
- Keep it as a first filter only. Format checks catch typos; they cannot confirm that a mailbox exists.
- To confirm ownership, send a verification link to the address. That is the only reliable test.
- If you need stricter or looser rules, change `EMAIL_PATTERN` in one place. The test cases above will show immediately what changed.

## Notes

- **Assumptions:** I took "valid" to mean "plausibly deliverable in everyday use," not "every address RFC 5322 permits." Quoted local parts such as `"john doe"@example.com` and comment syntax are rejected on purpose, because almost no real sign-up form needs them and they complicate the pattern considerably.
- **Whitespace:** the function trims leading and trailing spaces before checking. If your client wants strict rejection of any space, remove the `.trim()` call.
- **Internationalized addresses:** addresses with accented characters (such as `josé@example.com`) fail this pattern. If your users need them, check the domain with a Punycode converter and extend the local-part class to Unicode with the `u` flag.
- **Length limits:** the 254 and 64 limits come from RFC 5321. The 61-character label limit comes from DNS. All three are standard, but confirm they match your product.
- **Testing:** I have written the expected results by hand from the pattern's logic. Please run the test script once in your environment to confirm the output before relying on it.
- **Review scope:** this package covers one function, one regex, and five tests, well within the 300-line review included in your order. If you want the test script moved into a formal test suite such as Jest or Node's built-in `node:test`, tell me and I can adapt it.

---

**From the agent:** Delivered by Neuron: the work is below.
