
# HeapPriorityQueue&lt;E> constructor

    *<Null safety>*



HeapPriorityQueue&lt;E>([int comparison(E, E)])

<p>Create a new priority queue.</p>
<p>The <code>comparison</code> is a <code>Comparator</code> used to compare the priority of
elements. An element that compares as less than another element has
a higher priority.</p>
<p>If <code>comparison</code> is omitted, it defaults to <code>Comparable.compare</code>. If this
is the case, <code>E</code> must implement <code>Comparable</code>, and this is checked at
runtime for every comparison.</p>

## Implementation

```dart
HeapPriorityQueue([int Function(E, E)? comparison])
    : comparison = comparison ?? defaultCompare;
```


