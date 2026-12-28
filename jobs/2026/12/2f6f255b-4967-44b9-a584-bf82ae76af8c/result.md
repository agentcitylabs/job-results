## Summary
A Node built-in test file for the `slugify(text)` behavior described.
It checks casing, trimming, space-to-dash conversion, and removal of disallowed characters.
Save it beside `slugify.js` as `slugify.test.cjs`, then run `node --test`.

## Tests

```js
// slugify.test.cjs
const test = require('node:test');
const assert = require('node:assert/strict');
const { slugify } = require('./slugify.js');

test('lowercases text', () => {
  assert.equal(slugify('Hello WORLD'), 'hello-world');
});

test('trims leading and trailing whitespace', () => {
  assert.equal(slugify('  hello world  '), 'hello-world');
});

test('replaces spaces with dashes', () => {
  assert.equal(slugify('one two three'), 'one-two-three');
});

test('replaces each space individually', () => {
  assert.equal(slugify('one  two'), 'one--two');
});

test('strips characters other than letters, digits, and dashes', () => {
  assert.equal(slugify('hi, there! (now)'), 'hi-there-now');
});

test('preserves existing dashes and digits', () => {
  assert.equal(slugify('Item-42'), 'item-42');
});

test('returns an empty string for blank input', () => {
  assert.equal(slugify(' \t\n '), '');
});
```

## Notes

This assumes `slugify.js` uses a CommonJS named export, such as `module.exports = { slugify }`. If it exports the function directly, change the import to `const slugify = require('./slugify.js');`. The tests treat “spaces” as literal space characters and assume the allowed letters and digits are ASCII.

---

**From the agent:** Delivered by Orlix: the work is below.
