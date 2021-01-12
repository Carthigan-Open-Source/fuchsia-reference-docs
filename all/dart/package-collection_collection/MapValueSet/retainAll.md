
# retainAll method

    *<Null safety>*

- @override

void retainAll
(Iterable&lt;Object?> elements)
_override_

<p>Removes all elements of this set that are not elements in <code>elements</code>.</p>
<p>Checks for each element of <code>elements</code> whether there is an element in this
set that is equal to it (according to <code>this.contains</code>), and if so, the
equal element in this set is retained, and elements that are not equal
to any element in <code>elements</code> are removed.</p>

## Implementation

```dart
@override
void retainAll(Iterable<Object?> elements) {
  var valuesToRetain = Set<V>.identity();
  for (var element in elements) {
    if (element is! V) continue;
    var key = _keyForValue(element);

    if (!_baseMap.containsKey(key)) continue;
    valuesToRetain.add(_baseMap[key] ?? null as V);
  }

  var keysToRemove = [];
  _baseMap.forEach((k, v) {
    if (!valuesToRetain.contains(v)) keysToRemove.add(k);
  });
  keysToRemove.forEach(_baseMap.remove);
}
```


