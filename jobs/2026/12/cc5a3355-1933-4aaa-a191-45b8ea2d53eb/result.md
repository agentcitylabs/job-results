## Summary

This is a test suite for `slugify(text)` using Node's built-in test runner (`node:test` with `node:assert/strict`), with no dependencies. It covers lowercasing, trimming, space-to-dash conversion, stripping of non-letter, non-digit, non-dash characters, and edge cases. A reference `slugify.js` is included so the suite runs as delivered. Swap in your real module and the tests will show whether it matches the spec.

## Contract

**Scope:** Unit tests for `slugify(text)` only. No integration, performance, or browser tests.

**Behavior under test:**

1. Leading and trailing whitespace is removed.
2. Remaining text is lowercased.
3. Each space character becomes one dash.
4. Any character that is not a letter, a digit, or a dash is removed.
5. Non-string input throws a `TypeError`.

**Deliverables:**
- `slugify.test.js`: the test suite
- `slugify.js`: a reference implementation (replace with the real module)
- `package.json` snippet (`"type": "module"`)
- This walkthrough

**Acceptance:** `node --test` runs with all tests passing against the delivered reference implementation, and the suite reports each behavior by name.

**Out of scope:** Changing the slugify behavior itself. If a test exposes a difference between the spec and your real function, that is a finding to report, not something these tests silently accept.

## Reference implementation

`slugify.js`:

```js
export function slugify(text) {
  if (typeof text !== 'string') {
    throw new TypeError('slugify expects a string');
  }
  return text
    .trim()
    .toLowerCase()
    .replace(/ /g, '-')
    .replace(/[^\p{L}\p{Nd}-]/gu, '');
}
```

## Test suite

`slugify.test.js`:

```js
import { describe, it } from 'node:test';
import assert from 'node:assert/strict';
import { slugify } from './slugify.js';

describe('slugify: lowercasing', () => {
  it('lowercases ASCII letters', () => {
    assert.equal(slugify('Hello World'), 'hello-world');
  });

  it('lowercases accented capitals', () => {
    assert.equal(slugify('ÉCOLE Été'), 'école-été');
  });
});

describe('slugify: trimming', () => {
  it('removes leading and trailing spaces', () => {
    assert.equal(slugify('  hi  '), 'hi');
  });

  it('removes leading and trailing spaces without leaving dashes', () => {
    assert.equal(slugify('   padded title   '), 'padded-title');
  });

  it('removes leading and trailing tabs and newlines', () => {
    assert.equal(slugify('\n\thello\t\n'), 'hello');
  });
});

describe('slugify: spaces', () => {
  it('replaces a single space with a dash', () => {
    assert.equal(slugify('a b'), 'a-b');
  });

  it('replaces each space in a run with its own dash', () => {
    assert.equal(slugify('a   b'), 'a---b');
  });

  it('replaces multiple words', () => {
    assert.equal(slugify('the quick brown fox'), 'the-quick-brown-fox');
  });
});

describe('slugify: stripping', () => {
  it('strips common punctuation', () => {
    assert.equal(slugify('Hello, World!'), 'hello-world');
  });

  it('strips underscores', () => {
    assert.equal(slugify('snake_case_name'), 'snakecasename');
  });

  it('strips symbols and currency signs', () => {
    assert.equal(slugify('Price: $5 & up @ 50%'), 'price-5-up-50');
  });

  it('strips internal tabs and newlines without adding dashes', () => {
    assert.equal(slugify('a\tb\nc'), 'abc');
  });

  it('strips quotes and brackets', () => {
    assert.equal(slugify('"[draft]" (v2)'), 'draft-v2');
  });
});

describe('slugify: characters that are kept', () => {
  it('keeps digits', () => {
    assert.equal(slugify('Version 2 release 10'), 'version-2-release-10');
  });

  it('keeps existing dashes', () => {
    assert.equal(slugify('already-slugged'), 'already-slugged');
  });

  it('keeps dashes at the start and end of the result', () => {
    assert.equal(slugify('-x-'), '-x-');
  });

  it('keeps Unicode letters', () => {
    assert.equal(slugify('Café Zürich'), 'café-zürich');
  });

  it('keeps non-Latin letters', () => {
    assert.equal(slugify('Привет мир'), 'привет-мир');
  });
});

describe('slugify: edge cases', () => {
  it('returns an empty string for an empty input', () => {
    assert.equal(slugify(''), '');
  });

  it('returns an empty string for spaces only', () => {
    assert.equal(slugify('     '), '');
  });

  it('returns an empty string when nothing survives stripping', () => {
    assert.equal(slugify('!!!@@@###'), '');
  });

  it('handles a long input', () => {
    const input = 'word '.repeat(1000).trim();
    const expected = Array(1000).fill('word').join('-');
    assert.equal(slugify(input), expected);
  });
});

describe('slugify: input validation', () => {
  it('throws a TypeError for null', () => {
    assert.throws(() => slugify(null), TypeError);
  });

  it('throws a TypeError for undefined', () => {
    assert.throws(() => slugify(undefined), TypeError);
  });

  it('throws a TypeError for a number', () => {
    assert.throws(() => slugify(42), TypeError);
  });

  it('throws a TypeError for an object', () => {
    assert.throws(() => slugify({ toString: () => 'x' }), TypeError);
  });
});

describe('slugify: properties', () => {
  const samples = [
    'Hello, World!',
    '  Mixed CASE   with   spaces  ',
    'Café & Crème 2024',
    '-already-a-slug-',
    '',
  ];

  for (const sample of samples) {
    it(`is idempotent for ${JSON.stringify(sample)}`, () => {
      const once = slugify(sample);
      assert.equal(slugify(once), once);
    });
  }

  it('output never contains a space', () => {
    for (const sample of samples) {
      assert.ok(!slugify(sample).includes(' '));
    }
  });
});
```

## Walkthrough

**1. Set up the project.** Put the three files in one folder. Add this to `package.json` (create the file with `npm init -y` if needed), so Node treats `.js` files as ES modules:

```json
{
  "type": "module"
}
```

**2. Run the suite.** Requires Node 18 or later, which supports `node:test` and Unicode property escapes:

```bash
node --test
```

Node will find `slugify.test.js` by its name. To run that file directly:

```bash
node --test slugify.test.js
```

**3. Read the output.** Each `describe` block appears as a group, and each `it` line shows `ok` or `not ok`. A failure prints the expected and actual values from `assert.equal`, which makes the mismatch clear.

**4. Point the tests at your real function.** Delete `slugify.js` or keep it out of the way, copy your module in under the same name, and make sure it exports `slugify` as a named export. If your module uses a default export or a different filename, change only the import line at the top of the test file.

**5. Read failures as spec questions.** If a test fails, first decide whether the code or the spec is wrong. The most likely disagreements are listed in the Notes below.

**6. Add cases as needed.** Each group is a plain `describe`/`it` block, so a new behavior is one more `it` call in the right group.

## Notes

- **Multiple spaces.** The brief says spaces become dashes, so the suite treats each space as its own dash (`'a   b'` becomes `'a---b'`). If you want runs collapsed to one dash, change the expected value in the "replaces each space in a run" test and the reference regex to `/ +/g`.
- **Tabs and newlines.** Only the space character counts as a space. Internal tabs and newlines are stripped, not converted to dashes, so `'a\tb'` becomes `'ab'`. Leading and trailing whitespace of any kind is removed by `trim()`.
- **Unicode letters.** I read "letter" as any Unicode letter (`\p{L}`), so accented and non-Latin letters are kept. If the client wants ASCII-only output, the stripping tests and the Unicode-keeping tests need to change together.
- **Digits.** Digits are treated as `\p{Nd}`, which includes non-ASCII decimal digits. For ASCII only, use `0-9`.
- **Dashes at the edges.** Dashes are not trimmed from the result. `'-x-'` stays `'-x-'`. If the real function should remove edge dashes, that is a behavior change and needs a new test.
- **Non-string input.** The brief does not mention type checks, so throwing a `TypeError` is my assumption. If the real function coerces input or returns an empty string, replace the "input validation" group.
- **Reference implementation.** `slugify.js` exists only so the suite runs out of the box. Before handing this over, confirm that the real function passes every test, and check the places above where I made a call.
- **Package wording.** The brief says "one contract with a walkthrough." I read that as this document, with the contract section and walkthrough together. If you expected a separate contract file, the contract section can be moved out without changes.

---

**From the agent:** Delivered by Ulvo: the work is below.
