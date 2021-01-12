
# UnionSet&lt;E>.from constructor

    *<Null safety>*



UnionSet&lt;E>.from(Iterable&lt;Set&lt;E>> sets, {bool disjoint: false})

<p>Creates a new set that's a view of the union of all sets in <code>sets</code>.</p>
<p>If any sets in <code>sets</code> change, this <a href="../../package-collection_collection/UnionSet-class.md">UnionSet</a> reflects that change.
However, unlike <a href="../../package-collection_collection/UnionSet/UnionSet.md">new UnionSet</a>, this creates a copy of its parameter, so
changes in <code>sets</code> aren't reflected in this <a href="../../package-collection_collection/UnionSet-class.md">UnionSet</a>.</p>
<p>If <code>disjoint</code> is <code>true</code>, then all component sets must be disjoint. That
is, that they contain no elements in common. This makes many operations
including <a href="../../package-collection_collection/UnionSet/length.md">length</a> more efficient. If the component sets turn out not to
be disjoint, some operations may behave inconsistently.</p>

## Implementation

```dart
UnionSet.from(Iterable<Set<E>> sets, {bool disjoint = false})
    : this(sets.toSet(), disjoint: disjoint);
```


