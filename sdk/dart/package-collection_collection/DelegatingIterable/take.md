
# take method

    *<Null safety>*

- @override

Iterable&lt;E> take
(int n)
_inherited_

<p>Returns a lazy iterable of the <code>count</code> first elements of this iterable.</p>
<p>The returned <code>Iterable</code> may contain fewer than <code>count</code> elements, if <code>this</code>
contains fewer than <code>count</code> elements.</p>
<p>The elements can be computed by stepping through <a href="../../package-collection_collection/DelegatingIterable/iterator.md">iterator</a> until <code>count</code>
elements have been seen.</p>
<p>The <code>count</code> must not be negative.</p>

## Implementation

```dart
@override
Iterable<E> take(int n) => _base.take(n);
```


