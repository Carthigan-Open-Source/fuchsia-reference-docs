
# values property

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/maps.dart#L196)
    *<Null safety>*


Iterable&lt;V> values
  
_inherited_

<p>The values of <a href="../../package-collection_collection/CombinedMapView-class.md">this</a>.</p>
<p>The values are iterated in the order of their corresponding keys.
This means that iterating <a href="../../package-collection_collection/CombinedMapView/keys.md">keys</a> and <a href="../../package-collection_collection/CombinedMapView/values.md">values</a> in parallel will
provide matching pairs of keys and values.</p>
<p>The returned iterable has an efficient <code>length</code> method based on the
<a href="../../package-collection_collection/CombinedMapView/length.md">length</a> of the map. Its <code>Iterable.contains</code> method is based on
<code>==</code> comparison.</p>
<p>Modifying the map while iterating the
values may break the iteration.</p>

## Implementation

```dart
Iterable<V> get values => _MapBaseValueIterable<K, V>(this);
```


