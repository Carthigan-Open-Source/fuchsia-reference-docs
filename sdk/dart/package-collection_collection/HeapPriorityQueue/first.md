
# first property

    *<Null safety>*


E first
  
_override_

<p>Returns the next element that will be returned by <a href="../../package-collection_collection/HeapPriorityQueue/removeFirst.md">removeFirst</a>.</p>
<p>The element is not removed from the queue.</p>
<p>The queue must not be empty when this method is called.</p>

## Implementation

```dart
@override
E get first {
  if (_length == 0) throw StateError('No element');
  return _elementAt(0);
}
```


