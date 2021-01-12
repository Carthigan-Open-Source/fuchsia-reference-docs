
# toList method

    *<Null safety>*

- @override

List&lt;E> toList
()
_override_

<p>Returns a list of the elements of this queue in priority order.</p>
<p>The queue is not modified.</p>
<p>The order is the order that the elements would be in if they were
removed from this queue using <a href="../../package-collection_collection/HeapPriorityQueue/removeFirst.md">removeFirst</a>.</p>

## Implementation

```dart
@override
List<E> toList() => _toUnorderedList()..sort(comparison);
```


