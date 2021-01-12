
# values property

    *<Null safety>*


Iterable&lt;V> values
  
_override_

<p>The values of <a href="../../package-collection_collection/DelegatingMap-class.md">this</a>.</p>
<p>The values are iterated in the order of their corresponding keys.
This means that iterating <a href="../../package-collection_collection/DelegatingMap/keys.md">keys</a> and <a href="../../package-collection_collection/DelegatingMap/values.md">values</a> in parallel will
provide matching pairs of keys and values.</p>
<p>The returned iterable has an efficient <code>length</code> method based on the
<a href="../../package-collection_collection/DelegatingMap/length.md">length</a> of the map. Its <code>Iterable.contains</code> method is based on
<code>==</code> comparison.</p>
<p>Modifying the map while iterating the
values may break the iteration.</p>

## Implementation

```dart
@override
Iterable<V> get values => _base.values;
```


