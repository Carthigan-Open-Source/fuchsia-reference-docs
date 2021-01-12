
# keys property

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/map.dart#L355)
    *<Null safety>*


Iterable&lt;K> keys
  
_inherited_

<p>The keys of <a href="../../package-collection_collection/UnmodifiableMapMixin-class.md">this</a>.</p>
<p>The returned iterable has efficient <code>length</code> and <code>contains</code> operations,
based on <a href="../../package-collection_collection/UnmodifiableMapMixin/length.md">length</a> and <a href="../../package-collection_collection/UnmodifiableMapMixin/containsKey.md">containsKey</a> of the map.</p>
<p>The order of iteration is defined by the individual <code>Map</code> implementation,
but must be consistent between changes to the map.</p>
<p>Modifying the map while iterating the keys
may break the iteration.</p>

## Implementation

```dart
Iterable<K> get keys;
```


