# Architecture

The repository is intentionally small — a handful of helpers across two languages, so that connector indexing runs stay fast and predictable.

## Layout

```
src/utils.py       Python helpers: add, greet, fib
src/helpers.js     JS helpers: add, greet, slugify
tests/test_utils.py  pytest coverage for the Python side
docs/guide.md      Short usage guide
```

## Design notes

- Each helper is pure: no I/O, no global state, trivially testable.
- The JS and Python sides intentionally duplicate `add` and `greet` so the connector must distinguish files by extension and content.
- `fib` returns an empty list for non-positive input (see issue #9 and PR #11).
