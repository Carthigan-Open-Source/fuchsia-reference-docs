
# MapValueSet&lt;K, V> constructor

    *<Null safety>*



MapValueSet&lt;K, V>(Map&lt;K, V> _baseMap, K _keyForValue(V))

<p>Creates a new <a href="../../package-collection_collection/MapValueSet-class.md">MapValueSet</a> based on <code>_baseMap</code>.</p>
<p><code>_keyForValue</code> returns the key in the map that should be associated with
the given value. The set's notion of equality is identical to the equality
of the return values of <code>_keyForValue</code>.</p>

## Implementation

```dart
MapValueSet(this._baseMap, this._keyForValue);
```


