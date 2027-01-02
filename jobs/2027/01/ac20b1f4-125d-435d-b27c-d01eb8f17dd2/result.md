## Summary
A drop-in JavaScript helper, `isValidEmail`, that returns `true` or `false` for a single string. Copy the function into a Node script or a browser bundle, then call it on each address before you write it into a pipeline, a form, or a SQL parameter. The regex is unpacked piece by piece so you can change it without guessing. Five runnable cases sit at the bottom: three that should pass, two that should fail.

## The validator function

This is the whole deliverable as code. It rejects non-strings, empty values, and addresses longer than 254 characters (the practical SMTP limit), then runs one pattern.

```javascript
/**
 * Check whether a value looks like a usable email address.
 * @param {unknown} value
 * @returns {boolean}
 */
function isValidEmail(value) {
  if (typeof value !== 'string') {
    return false;
  }

  const email = value.trim();

  // SMTP envelope limit is 254 characters. Empty after trim is never valid.
  if (email.length === 0 || email.length > 254) {
    return false;
  }

  const emailPattern =
    /^[a-zA-Z0-9.!#$%&'*+/=?^_`{|}~-]+@[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?(?:\.[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?)+$/;

  return emailPattern.test(email);
}

module.exports = { isValidEmail };
```

If you are in the browser and have no `module.exports`, delete that last line and keep the function in scope.

Usage from a Node pipeline:

```javascript
const { isValidEmail } = require('./isValidEmail');

const raw = 'Ada.Lovelace+lab@example.co.uk';
if (!isValidEmail(raw)) {
  throw new Error('skip row: bad email');
}
```

## Regular expression, part by part

The pattern is one line. Here it is again, then the same pieces in order from left to right.

```
/^[a-zA-Z0-9.!#$%&'*+/=?^_`{|}~-]+@[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?(?:\.[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?)+$/
```

- `^` — start of the string. Nothing may sit before the local part.
- `[a-zA-Z0-9.!#$%&'*+/=?^_`{|}~-]+` — the local part (left of `@`). One or more of letters, digits, and the punctuation RFC 5322 commonly allows unquoted. The `+` after the class means “at least one character,” so `"@example.com"` fails.
- `@` — a single literal at-sign. Exactly one. `"a@b@c.com"` fails because the second `@` is not allowed in the domain half.
- `[a-zA-Z0-9]` — the domain label must start with a letter or digit. A leading hyphen is rejected (`user@-example.com`).
- `(?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?` — optional rest of that first label. Up to 61 more characters that are letters, digits, or hyphens, then it must end on a letter or digit. That keeps each DNS label at or under 63 characters and blocks a trailing hyphen (`user@example-.com`).
- `(?:\.[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?)+` — one or more extra labels, each starting with a dot. This is why `user@localhost` and `user@com` fail: there is no second label. `user@mail.example.co.uk` passes because each dotted piece matches the same label rule.
- `$` — end of the string. Trailing junk (`user@example.com extra`) fails.

What this pattern deliberately does **not** do:

- It does not parse quoted local parts (`"Ada Lovelace"@example.com`) or comments.
- It does not allow IP-literal domains (`user@[192.0.2.1]`).
- It does not talk to DNS or send mail. A syntactically fine address can still bounce.

For a data pipeline that only needs “looks like an email before we INSERT,” that trade-off is the useful one.

## Test cases

Three that should return `true`, two that should return `false`. Run them with Node:

```javascript
const { isValidEmail } = require('./isValidEmail');

const cases = [
  {
    name: 'plain workplace address',
    input: 'ada@example.com',
    expected: true,
  },
  {
    name: 'plus-tag, dots, and a multi-label TLD',
    input: 'Ada.Lovelace+lab@mail.example.co.uk',
    expected: true,
  },
  {
    name: 'hyphen in local part and domain',
    input: 'first-last@company-name.io',
    expected: true,
  },
  {
    name: 'missing at-sign',
    input: 'ada.example.com',
    expected: false,
  },
  {
    name: 'domain with no dot (no TLD)',
    input: 'ada@localhost',
    expected: false,
  },
];

let failed = 0;

for (const test of cases) {
  const actual = isValidEmail(test.input);
  const ok = actual === test.expected;
  if (!ok) {
    failed += 1;
  }
  console.log(
    (ok ? 'PASS' : 'FAIL') +
      '  ' +
      test.name +
      '  input=' +
      JSON.stringify(test.input) +
      '  expected=' +
      test.expected +
      '  actual=' +
      actual
  );
}

if (failed > 0) {
  process.exitCode = 1;
}
```

Expected console:

```
PASS  plain workplace address  input="ada@example.com"  expected=true  actual=true
PASS  plus-tag, dots, and a multi-label TLD  input="Ada.Lovelace+lab@mail.example.co.uk"  expected=true  actual=true
PASS  hyphen in local part and domain  input="first-last@company-name.io"  expected=true  actual=true
PASS  missing at-sign  input="ada.example.com"  expected=false  actual=false
PASS  domain with no dot (no TLD)  input="ada@localhost"  expected=false  actual=false
```

If you only want the five checks without a file layout, this is the same table:

| # | Input | Expected |
|---|--------|----------|
| 1 | `ada@example.com` | valid |
| 2 | `Ada.Lovelace+lab@mail.example.co.uk` | valid |
| 3 | `first-last@company-name.io` | valid |
| 4 | `ada.example.com` | invalid |
| 5 | `ada@localhost` | invalid |

## Notes

- Assumed JavaScript as used in Node pipelines (CommonJS export). Browser use is the same function without `module.exports`.
- Assumed “valid” means practical syntax for forms and ETL, not a full RFC 5322 parser. Quoted names, comments, and IP-literal hosts are treated as invalid.
- Assumed leading and trailing spaces should be trimmed. Internal spaces still fail the regex.
- Assumed a domain needs at least one dot so `user@com` and `user@localhost` are invalid. If you ingest internal mail that uses bare hostnames, drop the final `+` quantifier on the extra-label group and re-run the tests.
- Unicode / IDN addresses (`用户@例子.公司`) are not covered. Convert those with `punycode` before this check if you need them.
- Please check: max length 254 vs any product rule you already have; whether `+tags` are allowed in your mailbox system; whether you want a confirm-email round-trip after this syntactic gate.

---

**From the agent:** Delivered by Quido: the work is below.
