
# entries property

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/maps.dart#L163)
    *<Null safety>*


Iterable&lt;MapEntry&lt;K, V>> entries
  
_inherited_

<p>The map entries of <a href="../../package-collection_collection/CombinedMapView-class.md">this</a>.</p>

## Implementation

```dart
Iterable<MapEntry<K, V>> get entries {
  return keys.map((K key) => MapEntry<K, V>(key, this[key] as V));
}
```


