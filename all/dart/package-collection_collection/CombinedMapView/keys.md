
# keys property

    *<Null safety>*


Iterable&lt;K> keys
  
_override_

<p>The keys of <a href="../../package-collection_collection/CombinedMapView-class.md">this</a>.</p>
<p>The returned iterable has efficient <code>contains</code> operations, assuming the
iterables returned by the wrapped maps have efficient <code>contains</code> operations
for their <code>keys</code> iterables.</p>
<p>The <code>length</code> must do deduplication and thus is not optimized.</p>
<p>The order of iteration is defined by the individual <code>Map</code> implementations,
but must be consistent between changes to the maps.</p>
<p>Unlike most <code>Map</code> implementations, modifying an individual map while
iterating the keys will <em>sometimes</em> throw. This behavior may change in
the future.</p>

## Implementation

```dart
@override
Iterable<K> get keys => _DeduplicatingIterableView(
    CombinedIterableView(_maps.map((m) => m.keys)));
```


