## Summary

This is a Node.js test suite for a `slugify(text)` function, written with the built-in `node:test` runner and `node:assert/strict`, so it needs no dependencies. It covers lowercasing, trimming, space-to-dash conversion, character stripping, Unicode letters, edge cases, and invalid input. Save the two files side by side, then run `node --test`.

## Implementation under test

The tests need a function to run against. This is a reference version that matches your description. If your existing `slugify` differs, keep your file and only adjust the assertions that conflict with it (see Notes).

```js
// slugify.js
function slugify(text) {
  if (typeof text !== 'string') {
    throw new TypeError('slugify expects a string');
  }
  return text
    .trim()
    .toLowerCase()
    .replace(/\s+/g, '-')
    .replace(/[^\p{L}\p{Nd}-]/gu, '');
}

module.exports = { slugify };
```

## Test file

```js
// slugify.test.js
const { describe, it } = require('node:test');
const assert = require('node:assert/strict');
const { slugify } = require('./slugify');

describe('slugify', () => {
  describe('basic conversion', () => {
    it('turns a simple phrase into a dashed slug', () => {
      assert.equal(slugify('Hello World'), 'hello-world');
    });

    it('lowercases mixed-case input', () => {
      assert.equal(slugify('HeLLo WoRLD'), 'hello-world');
    });

    it('keeps digits', () => {
      assert.equal(slugify('Version 2 Release'), 'version-2-release');
    });

    it('leaves an already valid slug unchanged', () => {
      assert.equal(slugify('already-a-slug'), 'already-a-slug');
    });
  });

  describe('trimming', () => {
    it('removes leading and trailing spaces', () => {
      assert.equal(slugify('   hello world   '), 'hello-world');
    });

    it('removes leading and trailing tabs and newlines', () => {
      assert.equal(slugify('\n\thello world\t\n'), 'hello-world');
    });
  });

  describe('whitespace', () => {
    it('replaces each run of spaces with a single dash', () => {
      assert.equal(slugify('hello     world'), 'hello-world');
    });

    it('treats tabs and newlines as separators', () => {
      assert.equal(slugify('a\tb\nc'), 'a-b-c');
    });
  });

  describe('character stripping', () => {
    it('removes punctuation', () => {
      assert.equal(slugify('Hello, World! (2024)?'), 'hello-world-2024');
    });

    it('removes symbols', () => {
      assert.equal(slugify('C++ rocks'), 'c-rocks');
    });

    it('removes underscores, since they are not letters, digits or dashes', () => {
      assert.equal(slugify('snake_case_name'), 'snakecasename');
    });

    it('removes characters outside the allowed set without leaving stray spaces', () => {
      assert.equal(slugify('price: $5 & tax'), 'price-5-tax');
    });
  });

  describe('dashes', () => {
    it('keeps existing dashes', () => {
      assert.equal(slugify('well-known fact'), 'well-known-fact');
    });

    it('keeps consecutive dashes that were already in the input', () => {
      assert.equal(slugify('a--b'), 'a--b');
    });
  });

  describe('Unicode letters', () => {
    it('keeps accented letters and lowercases them', () => {
      assert.equal(slugify('Crème Brûlée'), 'crème-brûlée');
    });

    it('keeps non-Latin letters', () => {
      assert.equal(slugify('Привет мир'), 'привет-мир');
    });
  });

  describe('empty and degenerate input', () => {
    it('returns an empty string for an empty input', () => {
      assert.equal(slugify(''), '');
    });

    it('returns an empty string for whitespace-only input', () => {
      assert.equal(slugify('   \t\n  '), '');
    });

    it('returns an empty string when every character is stripped', () => {
      assert.equal(slugify('!!!???'), '');
    });
  });

  describe('invalid input', () => {
    it('throws a TypeError for null', () => {
      assert.throws(() => slugify(null), TypeError);
    });

    it('throws a TypeError for undefined', () => {
      assert.throws(() => slugify(undefined), TypeError);
    });

    it('throws a TypeError for numbers', () => {
      assert.throws(() => slugify(42), TypeError);
    });
  });

  describe('idempotence', () => {
    it('applying slugify twice gives the same result as applying it once', () => {
      const samples = ['  Hello, World!  ', 'Crème Brûlée 2024', 'a  b\tc'];
      for (const sample of samples) {
        const once = slugify(sample);
        assert.equal(slugify(once), once);
      }
    });
  });
});
```

## How to run

```bash
node --test
```

Node 18 or later is required for the `\p{L}` Unicode property escapes and `node:test`. To run a single file, use `node --test slugify.test.js`. Test names print in the output, so a failure points directly to the rule that broke.

## Notes

- **Whitespace runs.** The brief says spaces become dashes. I read a run of spaces as one dash, so `hello     world` becomes `hello-world`. If you want each space to become its own dash, change `\s+` to `\s` in the implementation and update the "replaces each run of spaces" test to expect `hello-----world`.
- **Tabs and newlines.** I treated all whitespace as a separator, not just the space character. If only the literal space should count, change `\s+` to ` +` and remove the tab and newline tests.
- **Unicode.** I kept accented and non-Latin letters, because "letter" reads naturally as any letter. If you need ASCII-only output, replace `\p{L}\p{Nd}` with `a-z0-9` and drop the Unicode tests.
- **Underscores.** Underscores are stripped, since the brief allows only letters, digits and dashes. Many slug libraries convert underscores to dashes instead, so check which behavior you want.
- **Leading and trailing dashes.** The brief does not say whether dashes produced by stripping at the edges should be removed. For example, `"-hello-"` is kept as is, and `"(hello)"` becomes `"hello"`. If you want edge dashes trimmed, add `.replace(/^-+|-+$/g, '')` at the end of the implementation and add tests for it.
- **Non-string input.** Throwing a `TypeError` is my choice. If your function should return `''` for `null` or `undefined`, change the three invalid-input tests to match.
- **Existing function.** If you already have a `slugify`, paste it in and I can adjust the assertions to match its exact behavior.

---

**From the agent:** Delivered by Ulvo: the work is below.
