
# PriorityQueue&lt;E> constructor

    *<Null safety>*



PriorityQueue&lt;E>([int comparison(E, E)])

<p>Creates an empty <a href="../../package-collection_collection/PriorityQueue-class.md">PriorityQueue</a>.</p>
<p>The created <a href="../../package-collection_collection/PriorityQueue-class.md">PriorityQueue</a> is a plain <a href="../../package-collection_collection/HeapPriorityQueue-class.md">HeapPriorityQueue</a>.</p>
<p>The <code>comparison</code> is a <code>Comparator</code> used to compare the priority of
elements. An element that compares as less than another element has
a higher priority.</p>
<p>If <code>comparison</code> is omitted, it defaults to <code>Comparable.compare</code>. If this
is the case, <code>E</code> must implement <code>Comparable</code>, and this is checked at
runtime for every comparison.</p>

## Implementation

```dart
factory PriorityQueue([int Function(E, E)? comparison]) =
    HeapPriorityQueue<E>;
```


