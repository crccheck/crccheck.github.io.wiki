## Prefer literal values

Be deliberate about when you use a derived or a literal value. If unsure, use the literal value.

I always use the literal value for regression tests. The test is documenting a specific case. It needs to be searchable/copy pastable.
Seeing actual values in tests is the simplest to write and read and maintain. If it breaks, it breaks in obvious and easy to fix ways.
Obviously, if the value changes frequently (more than once a year), use a derived value.

I _do_ use a derived value when I want to document a connection to something else.

### Example

Bad: What if your test doesn't actually do anything and `result["num_matches"]` is 0? This test would not catch it
```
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
