
# toSet method

    *<Null safety>*


Set&lt;E> toSet
()


<p>Return a comparator based set using the comparator of this queue.</p>
<p>The queue is not modified.</p>
<p>The returned <code>Set</code> is currently a <code>SplayTreeSet</code>,
but this may change as other ordered sets are implemented.</p>
<p>The set contains all the elements of this queue.
If an element occurs more than once in the queue,
the set will contain it only once.</p>

## Implementation

```dart
Set<E> toSet();
```


