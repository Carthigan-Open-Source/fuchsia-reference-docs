
# unorderedElements property

    *<Null safety>*


Iterable&lt;E> unorderedElements
  
_override_

<p>Provides efficient access to all the elements curently in the queue.</p>
<p>The operation is performed in the order they occur
in the underlying heap structure.</p>
<p>The order is stable as long as the queue is not modified.
The queue must not be modified during an iteration.</p>

## Implementation

```dart
@override
Iterable<E> get unorderedElements => _UnorderedElementsIterable<E>(this);
```


