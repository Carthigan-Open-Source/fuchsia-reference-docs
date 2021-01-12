
# hash method

    *<Null safety>*

- @override

int hash
(Object? o)
_override_

<p>Get a hashcode of an element.</p>
<p>The hashcode should be compatible with <a href="../../package-collection_collection/DeepCollectionEquality/equals.md">equals</a>, so that if
<code>equals(a, b)</code> then <code>hash(a) == hash(b)</code>.</p>

## Implementation

```dart
@override
int hash(Object? o) {
  if (o is Set) return SetEquality(this).hash(o);
  if (o is Map) return MapEquality(keys: this, values: this).hash(o);
  if (!_unordered) {
    if (o is List) return ListEquality(this).hash(o);
    if (o is Iterable) return IterableEquality(this).hash(o);
  } else if (o is Iterable) {
    return UnorderedIterableEquality(this).hash(o);
  }
  return _base.hash(o);
}
```


