
# unorderedElements property

    *<Null safety>*


Iterable&lt;E> unorderedElements
  


<p>Provides efficient access to all the elements curently in the queue.</p>
<p>The operation should be performed without copying or moving
the elements, if at all possible.</p>
<p>The elements are iterated in no particular order.
The order is stable as long as the queue is not modified.
The queue must not be modified during an iteration.</p>

## Implementation

```dart
Iterable<E> get unorderedElements;
```


