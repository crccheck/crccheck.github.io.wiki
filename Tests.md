## Prefer literal values

Be deliberate about when you use a derived or a literal value. If unsure, use the literal value.

I always use the literal value for regression tests. The test is documenting a specific case. It needs to be searchable/copy pastable.

I use the derived value when I want to document a connection in the test to something else.

### Example

Bad: What if your test doesn't actually do anything and `after - before` is 0? This test would not catch it
```
assert (after - before) == result["num_matches"]
```

versus this test. You immediately know more about what happened in the test and what the output actually looks like.

```
assert 1 == result["num_matches"]
```

Alternative:
If `num_matches` is not deterministic, you can't use a literal value, but you can throw in a sanity check.
```
assert (after - before) == result["num_matches"]
assert (after - before) > 0
```
