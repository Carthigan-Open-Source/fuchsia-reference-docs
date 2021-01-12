
# cast&lt;T> method

    *<Null safety>*


[QueueList](../../package-collection_collection/QueueList-class.md)&lt;T> cast
&lt;T>()
_override_

<p>Provides a view of this queue as a queue of <code>R</code> instances, if necessary.</p>
<p>If this queue contains only instances of <code>R</code>, all read operations
will work correctly. If any operation tries to access an element
that is not an instance of <code>R</code>, the access will throw instead.</p>
<p>Elements added to the queue (e.g., by using <a href="../../package-collection_collection/QueueList/addFirst.md">addFirst</a> or <a href="../../package-collection_collection/QueueList/addAll.md">addAll</a>)
must be instance of <code>R</code> to be valid arguments to the adding function,
and they must be instances of <code>E</code> as well to be accepted by
this queue as well.</p>

## Implementation

```dart
QueueList<T> cast<T>() => QueueList._castFrom<E, T>(this);
```


