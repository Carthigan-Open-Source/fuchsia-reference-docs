
# map&lt;K2, V2> method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/maps.dart#L167)
    *<Null safety>*


Map&lt;K2, V2> map
&lt;K2, V2>(MapEntry&lt;K2, V2> transform(K key, V value))
_inherited_

<p>Returns a new map where all entries of this map are transformed by
the given <code>f</code> function.</p>

## Implementation

```dart
Map<K2, V2> map<K2, V2>(MapEntry<K2, V2> transform(K key, V value)) {
  var result = <K2, V2>{};
  for (var key in this.keys) {
    var entry = transform(key, this[key] as V);
    result[entry.key] = entry.value;
  }
  return result;
}
```


