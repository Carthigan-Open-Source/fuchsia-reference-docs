
# removeFirst method

    *<Null safety>*

- @override

E removeFirst
()
_override_

<p>Removes and returns the element with the highest priority.</p>
<p>Repeatedly calling this method, without adding element in between,
is guaranteed to return elements in non-decreasing order as, specified by
<a href="../../package-collection_collection/HeapPriorityQueue/comparison.md">comparison</a>.</p>
<p>The queue must not be empty when this method is called.</p>

## Implementation

```dart
@override
E removeFirst() {
  if (_length == 0) throw StateError('No element');
  _modificationCount++;
  var result = _elementAt(0);
  var last = _removeLast();
  if (_length > 0) {
    _bubbleDown(last, 0);
  }
  return result;
}
```


