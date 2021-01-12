
# UnionSetController&lt;E> constructor

    *<Null safety>*



UnionSetController&lt;E>({bool disjoint: false})

<p>Creates a set of sets that provides a view of the union of those sets.</p>
<p>If <code>disjoint</code> is <code>true</code>, this assumes that all component sets are
disjoint—that is, that they contain no elements in common. This makes
many operations including <code>length</code> more efficient.</p>

## Implementation

```dart
UnionSetController({bool disjoint = false}) : this._(<Set<E>>{}, disjoint);
```


