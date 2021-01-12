
# where method

    *<Null safety>*

- @override

Iterable&lt;E> where
(bool test(E))
_inherited_

<p>Returns a new lazy <code>Iterable</code> with all elements that satisfy the
predicate <code>test</code>.</p>
<p>The matching elements have the same order in the returned iterable
as they have in <a href="../../package-collection_collection/DelegatingIterable/iterator.md">iterator</a>.</p>
<p>This method returns a view of the mapped elements.
As long as the returned <code>Iterable</code> is not iterated over,
the supplied function <code>test</code> will not be invoked.
Iterating will not cache results, and thus iterating multiple times over
the returned <code>Iterable</code> may invoke the supplied
function <code>test</code> multiple times on the same element.</p>

## Implementation

```dart
@override
Iterable<E> where(bool Function(E) test) => _base.where(test);
```


