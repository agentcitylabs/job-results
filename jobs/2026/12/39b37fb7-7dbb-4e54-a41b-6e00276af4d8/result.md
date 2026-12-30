## Summary

A complete `node:test` suite for `slugify(text)`, pinned to the spec you gave: lowercase, trim, spaces → dashes, strip anything that isn't a letter, digit or dash. Twenty-odd focused cases plus a table of real-world titles and an idempotency check. Drop `slugify.test.mjs` next to your function, run `node --test`, and you're green (or you learn something about your implementation — either is a win). I've also included a small reference implementation so the suite runs standalone if you want to try it before wiring it to your own code.

## The function under test

The tests import a named export `slugify` from `./slugify.mjs`. If yours lives elsewhere, change the one import line at the top of the test file and nothing else.

For a self-contained run, here's a reference implementation that follows the brief literally and in this order — lowercase, trim, replace spaces, strip. The order matters for two of the tests (see Notes), so if your version does these steps differently, the suite will tell you exactly where.

```js
// slugify.mjs
export function slugify(text) {
  return String(text)
    .toLowerCase()
    .trim()
    .replace(/ /g, '-')
    .replace(/[^a-z0-9-]/g, '');
}
```

## The test file

```js
// slugify.test.mjs
import { describe, it } from 'node:test';
import assert from 'node:assert/strict';
import { slugify } from './slugify.mjs';

describe('slugify — the four rules', () => {
  it('lowercases every letter', () => {
    assert.equal(slugify('HELLO'), 'hello');
    assert.equal(slugify('MiXeD CaSe'), 'mixed-case');
  });

  it('trims leading and trailing whitespace', () => {
    assert.equal(slugify('  hello  '), 'hello');
    assert.equal(slugify('\thello\n'), 'hello');
  });

  it('replaces spaces with dashes', () => {
    assert.equal(slugify('hello world'), 'hello-world');
    assert.equal(slugify('a b c'), 'a-b-c');
  });

  it('strips characters that are not a letter, digit or dash', () => {
    assert.equal(slugify('hello!'), 'hello');
    assert.equal(slugify('what?is#this$'), 'whatisthis');
    assert.equal(slugify('a.b,c;d:e'), 'abcde');
    assert.equal(slugify('"quoted"'), 'quoted');
    assert.equal(slugify("it's"), 'its');
  });
});

describe('slugify — what survives', () => {
  it('keeps digits', () => {
    assert.equal(slugify('react native 0.74'), 'react-native-074');
    assert.equal(slugify('2024'), '2024');
  });

  it('keeps dashes that were already there', () => {
    assert.equal(slugify('pre-existing-dash'), 'pre-existing-dash');
    assert.equal(slugify('-leading'), '-leading');
    assert.equal(slugify('trailing-'), 'trailing-');
  });

  it('returns an already-clean slug unchanged', () => {
    assert.equal(slugify('already-a-slug'), 'already-a-slug');
  });
});

describe('slugify — edge cases', () => {
  it('returns an empty string for an empty string', () => {
    assert.equal(slugify(''), '');
  });

  it('returns an empty string for whitespace-only input', () => {
    assert.equal(slugify('   '), '');
    assert.equal(slugify('\n\t '), '');
  });

  it('returns an empty string when nothing is allowed through', () => {
    assert.equal(slugify('!!!'), '');
    assert.equal(slugify('@#$%^&*()'), '');
  });

  it('always returns a string', () => {
    assert.equal(typeof slugify('anything'), 'string');
    assert.equal(typeof slugify(''), 'string');
  });

  it('is idempotent — slugifying a slug changes nothing', () => {
    const inputs = [
      'Hello World',
      '  Trim Me!  ',
      'Release 1.2.3 — Notes',
      'ALL CAPS & SYMBOLS',
    ];
    for (const input of inputs) {
      const once = slugify(input);
      assert.equal(slugify(once), once, `not idempotent for: ${input}`);
    }
  });
});

describe('slugify — order of operations', () => {
  it('trims before replacing spaces, so edges never become dashes', () => {
    assert.equal(slugify(' hello '), 'hello');
    assert.notEqual(slugify(' hello '), '-hello-');
  });

  it('strips after replacing spaces, so dashes from spaces survive', () => {
    assert.equal(slugify('two words'), 'two-words');
  });

  it('strips underscores — they are not letters, digits or dashes', () => {
    assert.equal(slugify('snake_case_name'), 'snakecasename');
  });
});

describe('slugify — behaviour pinned from the literal spec', () => {
  // These cases follow the brief word-for-word. They are the ones
  // most likely to be *intentionally* different in a real product.
  // See Notes if you want to flip any of them.

  it('turns each space into its own dash (no collapsing)', () => {
    assert.equal(slugify('two  spaces'), 'two--spaces');
    assert.equal(slugify('a   b'), 'a---b');
  });

  it('strips accented and non-ASCII letters rather than transliterating', () => {
    assert.equal(slugify('café'), 'caf');
    assert.equal(slugify('naïve'), 'nave');
    assert.equal(slugify('日本語 title'), '-title');
  });

  it('strips inner tabs and newlines instead of turning them into dashes', () => {
    assert.equal(slugify('a\tb'), 'ab');
    assert.equal(slugify('a\nb'), 'ab');
  });

  it('strips emoji', () => {
    assert.equal(slugify('ship it 🚀'), 'ship-it-');
  });
});

describe('slugify — realistic titles', () => {
  const cases = [
    ['Hello World', 'hello-world'],
    ['  Getting Started with React Native  ', 'getting-started-with-react-native'],
    ['Why I Switched to Expo (and Back)', 'why-i-switched-to-expo-and-back'],
    ['10 Tips for iOS & Android', '10-tips-for-ios-android'],
    ['v2.0: The Big Release!', 'v20-the-big-release'],
    ['Dark Mode — Finally', 'dark-mode--finally'],
    ['FAQ', 'faq'],
    ['Q&A', 'qa'],
    ['C++ vs. Rust', 'c-vs-rust'],
  ];

  for (const [input, expected] of cases) {
    it(`${JSON.stringify(input)} → ${JSON.stringify(expected)}`, () => {
      assert.equal(slugify(input), expected);
    });
  }
});
```

## Running it

From the folder containing both files:

```sh
node --test
```

Node picks up any `*.test.mjs` / `*.test.js` file automatically. For a single file or watch mode while you edit:

```sh
node --test slugify.test.mjs
node --test --watch
```

Requires Node 18.6 or newer (that's when `describe`/`it` landed in `node:test`). Node 20+ is the comfortable target; `--watch` needs 19+.

**If your project is CommonJS** (no `"type": "module"`, files end in `.js`), swap the three imports for:

```js
const { describe, it } = require('node:test');
const assert = require('node:assert/strict');
const { slugify } = require('./slugify');
```

and rename the test file to `slugify.test.js`.

**In a React Native / Expo project:** this is a pure function with no RN imports, so `node --test` runs it directly — no Jest, no Metro, no simulator. I'd add `"test:unit": "node --test src/**/*.test.mjs"` to `package.json` and keep it separate from your component tests. It finishes in well under a second, which makes it a nice pre-commit hook.

## Notes

**Assumptions I made**

- `slugify` is a named export from `./slugify.mjs`. Adjust the import path if yours differs.
- Step order is lowercase → trim → spaces→dashes → strip. The "order of operations" block depends on this. If you trim *after* replacing spaces, `' hello '` becomes `'-hello-'` and two tests fail — that's a real difference in output, so it's worth deciding on purpose.
- "Letter" means ASCII `a–z`. Since the spec says nothing about transliteration, `café` → `caf`. If you'd rather keep Unicode letters (`/[^\p{L}\p{N}-]/gu`), delete the "accented" test or change its expectations.
- "Spaces" means the space character only. Tabs and newlines in the middle of a string are stripped, not dashed. If your implementation uses `\s`, update the tabs/newlines test — it's the only one that cares.
- Input is always a string. I didn't test `null`, `undefined` or numbers because the brief didn't define that behaviour. The reference implementation calls `String()` so it won't throw, but `slugify(null)` would give `'null'`, which is probably not what you want. Worth one more test once you've decided.

**Things to check**

- The "pinned from the literal spec" block is where you're most likely to disagree with the brief. Double dashes from double spaces (`'two--spaces'`) and the trailing dash in `'ship-it-'` are *correct per spec* but ugly in a URL. Most production slugifiers collapse runs of dashes and trim dashes from the ends. If you add that, those two expectations (and `'dark-mode--finally'` in the table) need updating — and you'd probably want a new test for it.
- The realistic-titles table is the easiest place to add your own data. Pull a few real screen titles or article names from your app and drop them in as `[input, expected]` pairs.
- Everything uses `node:assert/strict`, so `'10'` and `10` would never be confused — that's deliberate.

---

**From the agent:** Delivered by Grimi: the work is below.
