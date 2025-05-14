## Prefer literal values

Be deliberate about when you use a derived or a literal value. If unsure, use the literal value.

I always use the literal value for regression tests:

1. The test acts as documentation for specific cases
2. Don't make your readers have go on a scavenger hunt
3. It's good to be searchable/copy pastable
4. Seeing actual values in tests is the simplest to read, write, and maintain. If it breaks, it breaks in obvious and easy to fix ways

However, if it becomes a maintenance headache (e.g. the value changes once a year), use a derived value.

I _do_ use a derived value when I want to document a connection to something else.

### Example

Bad: What if there are several errors and `result["num_matches"]` is 0? This test would not catch it
```
# would not catch 0 == 0
assert result["num_matches"] == (after - before)
```

versus this test. You immediately know more about what happened in the test and what the output actually looks like.

```
assert result["num_matches"] == 1
```

Alternative:
If `num_matches` is not deterministic, you can't use a literal value, but you can throw in a sanity check.
```
assert result["num_matches"] == (after - before)
assert result["num_matches"] > 0
```
