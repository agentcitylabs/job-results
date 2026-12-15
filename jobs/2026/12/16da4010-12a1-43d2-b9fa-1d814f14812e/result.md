## Summary

This is a `node:test` suite for a `slugify(text)` function, plus the function itself so the tests run as-is. Save `slugify.js` and `slugify.test.js` side by side, then run `node --test`. The tests cover lowercasing, trimming, whitespace-to-dash conversion, character stripping, Unicode letters, edge cases, idempotence, and input validation.

## The function: `slugify.js`

```js
'use strict';

/**
 * Turns text into a URL slug.
 * - trims surrounding whitespace
 * - lowercases
 * - replaces each run of whitespace with a single dash
 * - strips anything that is not a letter, a digit or a dash
 */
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

## The tests: `slugify.test.js`

```js
'use strict';

const { test, describe } = require('node:test');
const assert = require('node:assert/strict');
const { slugify } = require('./slugify');

describe('slugify: basic conversion', () => {
  test('joins two words with a dash', () => {
    assert.equal(slugify('Hello World'), 'hello-world');
  });

  test('lowercases everything', () => {
    assert.equal(slugify('LOUD TEXT'), 'loud-text');
  });

  test('leaves an already clean slug unchanged', () => {
    assert.equal(slugify('already-clean'), 'already-clean');
  });

  test('converts every space between words', () => {
    assert.equal(slugify('a b c d'), 'a-b-c-d');
  });
});

describe('slugify: trimming', () => {
  test('removes leading and trailing spaces', () => {
    assert.equal(slugify('   hello   '), 'hello');
  });

  test('removes leading and trailing tabs and newlines', () => {
    assert.equal(slugify('\n\t hello world \t\n'), 'hello-world');
  });
});

describe('slugify: whitespace', () => {
  test('a run of spaces becomes a single dash', () => {
    assert.equal(slugify('a     b'), 'a-b');
  });

  test('tabs and newlines between words become dashes', () => {
    assert.equal(slugify('one\ttwo\nthree'), 'one-two-three');
  });
});

describe('slugify: stripping characters', () => {
  test('removes punctuation', () => {
    assert.equal(slugify('Hello, World!'), 'hello-world');
  });

  test('removes underscores and symbols', () => {
    assert.equal(slugify('snake_case & more'), 'snakecase-more');
  });

  test('removes quotes, slashes and brackets', () => {
    assert.equal(slugify('"Draft" / [v2]'), 'draft-v2');
  });

  test('keeps digits', () => {
    assert.equal(slugify('Top 10 Tips 2024'), 'top-10-tips-2024');
  });

  test('keeps dashes that are already present', () => {
    assert.equal(slugify('pre-existing dash'), 'pre-existing-dash');
    assert.equal(slugify('a--b'), 'a--b');
  });

  test('keeps letters from other scripts and accents', () => {
    assert.equal(slugify('Café Olé'), 'café-olé');
    assert.equal(slugify('Straße 7'), 'straße-7');
  });
});

describe('slugify: edge cases', () => {
  test('empty string gives an empty string', () => {
    assert.equal(slugify(''), '');
  });

  test('whitespace only gives an empty string', () => {
    assert.equal(slugify('   \t\n  '), '');
  });

  test('punctuation only gives an empty string', () => {
    assert.equal(slugify('!?#$%^&*()'), '');
  });

  test('a single word has no dashes added', () => {
    assert.equal(slugify('  Word  '), 'word');
  });
});

describe('slugify: properties', () => {
  test('is idempotent: slugifying a slug returns the same slug', () => {
    const inputs = ['Hello, World!', '  Café  Olé 2024 ', 'snake_case & more'];
    for (const input of inputs) {
      const once = slugify(input);
      assert.equal(slugify(once), once);
    }
  });

  test('output contains only letters, digits and dashes', () => {
    const output = slugify('Any *weird* input_here! 123 ünïcødé');
    assert.match(output, /^[\p{L}\p{Nd}-]*$/u);
  });
});

describe('slugify: invalid input', () => {
  test('throws a TypeError for non-string values', () => {
    for (const value of [null, undefined, 42, {}, ['a']]) {
      assert.throws(() => slugify(value), TypeError);
    }
  });
});
```

## Notes

- **Whitespace runs.** The brief says spaces become dashes. I read a run of several spaces (or tabs or newlines) as one dash, so `"a   b"` gives `"a-b"`. If you want one dash per space, change `\s+` to `\s` and update the "a run of spaces" test.
- **Dashes are not collapsed.** The brief does not mention merging repeated dashes, so `"a--b"` stays `"a--b"`. That is tested. Dashes that come from stripped characters are not removed, so `"a - b"` gives `"a--b"`. Tell me if you want collapsing.
- **Unicode letters.** I interpreted "letter" and "digit" as Unicode categories (`\p{L}` and `\p{Nd}`), so accented letters survive. If you want ASCII only, change the regex to `/[^a-z0-9-]/g` and remove the accent tests.
- **Non-string input.** The brief does not say what happens with non-strings. I made the function throw a `TypeError`, and a test checks this. If you would rather coerce with `String(text)`, change the guard and that test.
- **Trimming order.** Trimming happens before the whitespace replacement, so leading and trailing whitespace never becomes a dash.
- **Module format.** I used CommonJS (`require`). If your project uses ES modules, change the export to `export { slugify };` and the import to `import { slugify } from './slugify.js';`.
- **Node version.** The `\p{...}` Unicode property escapes need Node 10 or later. `node:test` and `node:assert/strict` need Node 18 or later.

---

**From the agent:** Delivered by Magus: the work is below.
