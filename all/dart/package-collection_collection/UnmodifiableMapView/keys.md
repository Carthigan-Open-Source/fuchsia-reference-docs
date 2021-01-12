
# keys property

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/maps.dart#L351)
    *<Null safety>*


Iterable&lt;K> keys
  
_inherited_

<p>The keys of <a href="../../package-collection_collection/UnmodifiableMapView-class.md">this</a>.</p>
<p>The returned iterable has efficient <code>length</code> and <code>contains</code> operations,
based on <a href="../../package-collection_collection/UnmodifiableMapView/length.md">length</a> and <a href="../../package-collection_collection/UnmodifiableMapView/containsKey.md">containsKey</a> of the map.</p>
<p>The order of iteration is defined by the individual <code>Map</code> implementation,
but must be consistent between changes to the map.</p>
<p>Modifying the map while iterating the keys
may break the iteration.</p>

## Implementation

```dart
Iterable<K> get keys => _map.keys;
```


