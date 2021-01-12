
# CanonicalizedMap&lt;C, K, V>.from constructor

    *<Null safety>*



CanonicalizedMap&lt;C, K, V>.from(Map&lt;K, V> other, C canonicalize(K key), {bool isValidKey(K key)})

<p>Creates a canonicalized map that is initialized with the key/value pairs
of <code>other</code>.</p>
<p>The <code>canonicalize</code> function should return the canonical value for the
given key. Keys with the same canonical value are considered equivalent.</p>
<p>The <code>isValidKey</code> function is called before calling <code>canonicalize</code> for
methods that take arbitrary objects. It can be used to filter out keys
that can't be canonicalized.</p>

## Implementation

```dart
CanonicalizedMap.from(Map<K, V> other, C Function(K key) canonicalize,
    {bool Function(K key)? isValidKey})
    : _canonicalize = canonicalize,
      _isValidKeyFn = isValidKey {
  addAll(other);
}
```


