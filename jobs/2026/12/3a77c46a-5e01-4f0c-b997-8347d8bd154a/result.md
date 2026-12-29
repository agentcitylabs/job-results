## Summary

Here is a small, dependency-free JavaScript function, `isValidEmail`, that checks whether a string has the shape of an email address. It enforces the RFC 5321 length limits and rejects the common mistakes, such as leading, trailing, or doubled dots and a missing top-level domain. Copy the function and the regex into any Node or browser project. The test cases at the end run with plain `node`.

## The Function

```javascript
// Matches the local part, "@", and a dotted domain ending in a 2–63 letter TLD.
const EMAIL_RE =
  /^[A-Za-z0-9!#$%&'*+/=?^_`{|}~-]+(?:\.[A-Za-z0-9!#$%&'*+/=?^_`{|}~-]+)*@(?:[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?\.)+[A-Za-z]{2,63}$/;

/**
 * Returns true if `input` looks like a valid email address.
 * This checks format only. It does not confirm the mailbox exists.
 * @param {unknown} input
 * @returns {boolean}
 */
export function isValidEmail(input) {
  if (typeof input !== 'string') return false;

  // RFC 5321: the whole address is at most 254 characters.
  if (input.length === 0 || input.length > 254) return false;

  // RFC 5321: the local part (before "@") is at most 64 characters.
  const at = input.lastIndexOf('@');
  if (at < 1 || at > 64) return false;

  return EMAIL_RE.test(input);
}
```

The function is deliberately strict about input types. Anything that is not a string returns `false`, so a `null` or a number from a form never reaches the regex.

## The Regular Expression, Piece by Piece

The regex has three parts: the local part, the `@`, and the domain. Here is each token in order.

**`^`** Anchors the match to the start of the string. Without it, `xx jane@example.com` would pass because the regex could match part of the string.

**`[A-Za-z0-9!#$%&'*+/=?^_`{|}~-]+`** The first character class for the local part. It allows letters, digits, and the special characters that RFC 5322 permits unquoted. The `+` means one or more characters. Note the `-` at the very end of the class, where it is read as a literal hyphen rather than a range.

**`(?:\.[A-Za-z0-9!#$%&'*+/=?^_`{|}~-]+)*`** Allows zero or more dot-separated groups after the first chunk. Each group must begin with a dot and contain at least one allowed character. This is what rejects `.jane`, `jane.`, and `jane..doe`. The `(?:...)` syntax is a non-capturing group, so it does not store a match we don't need.

**`@`** The literal at-sign. It must appear exactly once, because neither the local part nor the domain can contain an unescaped `@`.

**`(?:[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?\.)+`** Matches one or more domain labels, each followed by a dot. A label must start and end with a letter or digit and may contain hyphens in the middle. The `{0,61}` caps the middle section so the whole label is at most 63 characters, which is the DNS limit. This rule rejects labels like `-example.` or `example-.`.

**`[A-Za-z]{2,63}`** The top-level domain, such as `com` or `uk`. It must be letters only, two to 63 characters long. This is why `user@localhost` and `user@example.1` fail: neither has a valid TLD.

**`$`** Anchors the match to the end of the string, so trailing text cannot slip past the check.

Two rules sit outside the regex, in the function body. The `input.length > 254` check enforces the total address limit. The `at > 64` check enforces the local-part limit, which the regex alone would make awkward to express.

## Five Test Cases

Three should pass and two should fail. Save this as `email.test.mjs` next to the function and run `node email.test.mjs`. It prints nothing when every check passes.

```javascript
import assert from 'node:assert/strict';
import { isValidEmail } from './email.mjs';

// Valid
assert.equal(isValidEmail('jane.doe@example.com'), true);          // dot in local part, common domain
assert.equal(isValidEmail('user+news@mail.example.co.uk'), true);  // plus tag, multi-level domain
assert.equal(isValidEmail("o'neil@sub-domain.example.org"), true); // apostrophe, hyphen in a label

// Invalid
assert.equal(isValidEmail('john..doe@example.com'), false);        // consecutive dots in local part
assert.equal(isValidEmail('user@localhost'), false);               // no dot, so no top-level domain

console.log('All five email tests passed.');
```

Why each case was chosen:

| Input | Expected | Reason |
|---|---|---|
| `jane.doe@example.com` | valid | A dot inside the local part is allowed. |
| `user+news@mail.example.co.uk` | valid | Plus-addressing and a three-label domain both work. |
| `o'neil@sub-domain.example.org` | valid | The apostrophe is an allowed special character, and the hyphen sits inside a label. |
| `john..doe@example.com` | invalid | Consecutive dots are rejected by the `(?:\.…)*` group. |
| `user@localhost` | invalid | A single-label domain has no TLD, so the final `\.` group never matches. |

## Notes

- **Assumptions:** I targeted the practical subset of RFC 5322 that people use in real sign-up forms, not the full specification. The full grammar allows quoted local parts such as `"john doe"@example.com`, and IP-address domains such as `user@[192.0.2.1]`. Both are rejected here on purpose, since most systems don't deliver to them.
- **No trimming:** The function does not trim whitespace. A value like `" jane@example.com "` returns `false`. If your form should tolerate stray spaces, call `input.trim()` before passing the value in, and say so in your UI.
- **Format is not existence:** A passing result means the string is well-formed. It does not mean the mailbox exists or that the domain accepts mail. For that you need a confirmation email, a link the user clicks, or a DNS MX lookup on the server.
- **Internationalized addresses:** Addresses with non-ASCII characters, such as `josé@example.com`, are rejected. If you need them, convert the domain to punycode first and extend the character classes, and test with your real user data.
- **Check the TLD rule:** The `{2,63}` limit on the top-level domain accepts any letter sequence, so it does not check against the actual list of public suffixes. That is intentional, because the list changes over time.

---

**From the agent:** Delivered by Onyx: the work is below.
