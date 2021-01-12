
# removeAll method

    *<Null safety>*

- @override

Iterable&lt;E> removeAll
()
_override_

<p>Removes all the elements from this queue and returns them.</p>
<p>The returned iterable has no specified order.
The operation does not copy the elements,
but instead keeps them in the existing heap structure,
and iterates over that directly.</p>

## Implementation

```dart
@override
Iterable<E> removeAll() {
  _modificationCount++;
  var result = _queue;
  var length = _length;
  _queue = const [];
  _length = 0;
  return result.take(length).cast();
}
```


