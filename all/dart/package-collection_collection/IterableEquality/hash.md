
# hash method

    *<Null safety>*

- @override

int hash
(Iterable&lt;E>? elements)
_override_

<p>Get a hashcode of an element.</p>
<p>The hashcode should be compatible with <a href="../../package-collection_collection/IterableEquality/equals.md">equals</a>, so that if
<code>equals(a, b)</code> then <code>hash(a) == hash(b)</code>.</p>

## Implementation

```dart
@override
int hash(Iterable<E>? elements) {
  if (elements == null) return null.hashCode;
  // Jenkins's one-at-a-time hash function.
  var hash = 0;
  for (var element in elements) {
    var c = _elementEquality.hash(element);
    hash = (hash + c) & _HASH_MASK;
    hash = (hash + (hash << 10)) & _HASH_MASK;
    hash ^= (hash >> 6);
  }
  hash = (hash + (hash << 3)) & _HASH_MASK;
  hash ^= (hash >> 11);
  hash = (hash + (hash << 15)) & _HASH_MASK;
  return hash;
}
```


