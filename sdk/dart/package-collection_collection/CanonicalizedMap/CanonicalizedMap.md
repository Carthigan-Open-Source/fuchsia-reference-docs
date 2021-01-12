
# CanonicalizedMap&lt;C, K, V> constructor

    *<Null safety>*



CanonicalizedMap&lt;C, K, V>(C canonicalize(K key), {bool isValidKey(K key)})

<p>Creates an empty canonicalized map.</p>
<p>The <code>canonicalize</code> function should return the canonical value for the
given key. Keys with the same canonical value are considered equivalent.</p>
<p>The <code>isValidKey</code> function is called before calling <code>canonicalize</code> for
methods that take arbitrary objects. It can be used to filter out keys
that can't be canonicalized.</p>

## Implementation

```dart
CanonicalizedMap(C Function(K key) canonicalize,
    {bool Function(K key)? isValidKey})
    : _canonicalize = canonicalize,
      _isValidKeyFn = isValidKey;
```


