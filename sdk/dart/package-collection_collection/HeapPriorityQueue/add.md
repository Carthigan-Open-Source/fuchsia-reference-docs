
# add method

    *<Null safety>*

- @override

void add
(E element)
_override_

<p>Adds element to the queue.</p>
<p>The element will become the next to be removed by <a href="../../package-collection_collection/HeapPriorityQueue/removeFirst.md">removeFirst</a>
when all elements with higher priority have been removed.</p>

## Implementation

```dart
@override
void add(E element) {
  _modificationCount++;
  _add(element);
}
```


