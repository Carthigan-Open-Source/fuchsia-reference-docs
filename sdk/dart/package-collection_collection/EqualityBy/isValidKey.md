
# isValidKey method

    *<Null safety>*

- @override

bool isValidKey
(Object? o)
_override_

<p>Test whether an object is a valid argument to <a href="../../package-collection_collection/EqualityBy/equals.md">equals</a> and <a href="../../package-collection_collection/EqualityBy/hash.md">hash</a>.</p>
<p>Some implementations may be restricted to only work on specific types
of objects.</p>

## Implementation

```dart
@override
bool isValidKey(Object? o) {
  if (o is E) {
    final value = _comparisonKey(o);
    return value is F && _inner.isValidKey(value);
  }
  return false;
}
```


