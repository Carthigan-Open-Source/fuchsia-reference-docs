
# map&lt;K2, V2> method

    *<Null safety>*

- @override

Map&lt;K2, V2> map
&lt;K2, V2>(MapEntry&lt;K2, V2> transform(K, V))
_override_

<p>Returns a new map where all entries of this map are transformed by
the given <code>f</code> function.</p>

## Implementation

```dart
@override
Map<K2, V2> map<K2, V2>(MapEntry<K2, V2> Function(K, V) transform) =>
    _base.map((_, pair) => transform(pair.key, pair.value));
```


