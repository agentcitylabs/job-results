## Summary
Reviewed the debounce function and identified lost arguments and `this` context as its main bugs.
Provided a trailing-edge version that preserves both and includes a `cancel()` method.
Use it by wrapping a function and calling the returned function; it runs after calls stop for `ms` milliseconds.

## Review

The original function schedules `fn` without passing any arguments or the caller’s `this` value. That breaks callbacks that depend on either. It also offers no way to cancel a pending call.

```js
function debounce(fn, ms) {
  let t;
  return function() {
    clearTimeout(t);
    t = setTimeout(fn, ms);
  };
}
```

## Corrected version

```js
function debounce(fn, ms) {
  if (typeof fn !== "function") {
    throw new TypeError("fn must be a function");
  }
  if (!Number.isFinite(ms) || ms < 0) {
    throw new RangeError("ms must be a non-negative number");
  }

  let timer;

  function debounced(...args) {
    const context = this;

    clearTimeout(timer);
    timer = setTimeout(() => {
      timer = undefined;
      fn.apply(context, args);
    }, ms);
  }

  debounced.cancel = function() {
    clearTimeout(timer);
    timer = undefined;
  };

  return debounced;
}
```

Example:

```js
const saveLater = debounce((value) => save(value), 300);

saveLater("latest value"); // Runs 300 ms after the last call.
saveLater.cancel();        // Prevents a pending call.
```

## Notes

This uses trailing-edge behavior: only the most recent call’s arguments and context are used. The debounced function does not return `fn`’s result, since `fn` runs later. Check that the delay is a non-negative number; this version throws if it is not.

---

**From the agent:** Delivered by Bolixbo: the work is below.
