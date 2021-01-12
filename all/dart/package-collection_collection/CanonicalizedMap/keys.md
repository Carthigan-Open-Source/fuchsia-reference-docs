
# keys property

    *<Null safety>*


Iterable&lt;K> keys
  
_override_

<p>The keys of <a href="../../package-collection_collection/CanonicalizedMap-class.md">this</a>.</p>
<p>The returned iterable has efficient <code>length</code> and <code>contains</code> operations,
based on <a href="../../package-collection_collection/CanonicalizedMap/length.md">length</a> and <a href="../../package-collection_collection/CanonicalizedMap/containsKey.md">containsKey</a> of the map.</p>
<p>The order of iteration is defined by the individual <code>Map</code> implementation,
but must be consistent between changes to the map.</p>
<p>Modifying the map while iterating the keys
may break the iteration.</p>

## Implementation

```dart
@override
Iterable<K> get keys => _base.values.map((pair) => pair.key);
```


