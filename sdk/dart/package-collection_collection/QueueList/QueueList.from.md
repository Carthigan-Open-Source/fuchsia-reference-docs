
# QueueList&lt;E>.from constructor

    *<Null safety>*



QueueList&lt;E>.from(Iterable&lt;E> source)

<p>Create a queue initially containing the elements of <code>source</code>.</p>

## Implementation

```dart
factory QueueList.from(Iterable<E> source) {
  if (source is List) {
    var length = source.length;
    var queue = QueueList<E>(length + 1);
    assert(queue._table.length > length);
    var sourceList = source;
    queue._table.setRange(0, length, sourceList, 0);
    queue._tail = length;
    return queue;
  } else {
    return QueueList<E>()..addAll(source);
  }
}
```


