
# lookup method

    *<Null safety>*

- @override

E? lookup
(Object? element)
_override_

<p>If an object equal to <code>object</code> is in the set, return it.</p>
<p>Checks whether <code>object</code> is in the set, like <a href="../../package-collection_collection/UnionSet/contains.md">contains</a>, and if so,
returns the object in the set, otherwise returns <code>null</code>.</p>
<p>If the equality relation used by the set is not identity,
then the returned object may not be <em>identical</em> to <code>object</code>.
Some set implementations may not be able to implement this method.
If the <a href="../../package-collection_collection/UnionSet/contains.md">contains</a> method is computed,
rather than being based on an actual object instance,
then there may not be a specific object instance representing the
set element.</p>

## Implementation

```dart
@override
E? lookup(Object? element) {
  for (var set in _sets) {
    var result = set.lookup(element);
    if (result != null || set.contains(null)) return result;
  }
  return null;
}
```


