
# hash method

    *<Null safety>*

- @override

int hash
(Map&lt;K, V>? map)
_override_

<p>Get a hashcode of an element.</p>
<p>The hashcode should be compatible with <a href="../../package-collection_collection/MapEquality/equals.md">equals</a>, so that if
<code>equals(a, b)</code> then <code>hash(a) == hash(b)</code>.</p>

## Implementation

```dart
@override
int hash(Map<K, V>? map) {
  if (map == null) return null.hashCode;
  var hash = 0;
  for (var key in map.keys) {
    var keyHash = _keyEquality.hash(key);
    var valueHash = _valueEquality.hash(map[key] as V);
    hash = (hash + 3 * keyHash + 7 * valueHash) & _HASH_MASK;
  }
  hash = (hash + (hash << 3)) & _HASH_MASK;
  hash ^= (hash >> 11);
  hash = (hash + (hash << 15)) & _HASH_MASK;
  return hash;
}
```


