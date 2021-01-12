
# toSet method

    *<Null safety>*

- @override

Set&lt;E> toSet
()
_override_

<p>Return a comparator based set using the comparator of this queue.</p>
<p>The queue is not modified.</p>
<p>The returned <code>Set</code> is currently a <code>SplayTreeSet</code>,
but this may change as other ordered sets are implemented.</p>
<p>The set contains all the elements of this queue.
If an element occurs more than once in the queue,
the set will contain it only once.</p>

## Implementation

```dart
@override
Set<E> toSet() {
  var set = SplayTreeSet<E>(comparison);
  for (var i = 0; i < _length; i++) {
    set.add(_elementAt(i));
  }
  return set;
}
```


