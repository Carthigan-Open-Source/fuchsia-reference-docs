
# whereType&lt;T> method

    *<Null safety>*

- @override

Iterable&lt;T> whereType
&lt;T>()
_inherited_

<p>Returns a new lazy <code>Iterable</code> with all elements that have type <code>T</code>.</p>
<p>The matching elements have the same order in the returned iterable
as they have in <a href="../../package-collection_collection/DelegatingIterable/iterator.md">iterator</a>.</p>
<p>This method returns a view of the mapped elements.
Iterating will not cache results, and thus iterating multiple times over
the returned <code>Iterable</code> may yield different results,
if the underlying elements change between iterations.</p>

## Implementation

```dart
@override
Iterable<T> whereType<T>() => _base.whereType<T>();
```


