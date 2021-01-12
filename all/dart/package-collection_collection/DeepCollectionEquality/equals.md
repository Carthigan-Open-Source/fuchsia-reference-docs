
# equals method

    *<Null safety>*

- @override

bool equals
(dynamic e1, dynamic e2)
_override_

<p>Compare two elements for being equal.</p>
<p>This should be a proper equality relation.</p>

## Implementation

```dart
@override
bool equals(e1, e2) {
  if (e1 is Set) {
    return e2 is Set && SetEquality(this).equals(e1, e2);
  }
  if (e1 is Map) {
    return e2 is Map && MapEquality(keys: this, values: this).equals(e1, e2);
  }
  if (!_unordered) {
    if (e1 is List) {
      return e2 is List && ListEquality(this).equals(e1, e2);
    }
    if (e1 is Iterable) {
      return e2 is Iterable && IterableEquality(this).equals(e1, e2);
    }
  } else if (e1 is Iterable) {
    if (e1 is List != e2 is List) return false;
    return e2 is Iterable && UnorderedIterableEquality(this).equals(e1, e2);
  }
  return _base.equals(e1, e2);
}
```


