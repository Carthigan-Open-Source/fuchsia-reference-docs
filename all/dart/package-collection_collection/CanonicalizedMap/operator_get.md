
# operator [] method

    *<Null safety>*

- @override

V? operator []
(Object? key)
_override_

<p>Returns the value for the given <code>key</code> or null if <code>key</code> is not in the map.</p>
<p>Some maps allow keys to have <code>null</code> as a value.
For those maps, a lookup using this operator cannot distinguish between a
key not being in the map and the key having a <code>null</code> value.
Methods like <a href="../../package-collection_collection/CanonicalizedMap/containsKey.md">containsKey</a> or <a href="../../package-collection_collection/CanonicalizedMap/putIfAbsent.md">putIfAbsent</a> can be used if the distinction
is important.</p>

## Implementation

```dart
@override
V? operator [](Object? key) {
  if (!_isValidKey(key)) return null;
  var pair = _base[_canonicalize(key as K)];
  return pair == null ? null : pair.value;
}
```


