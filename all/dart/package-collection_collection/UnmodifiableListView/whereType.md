
# whereType&lt;T> method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L213)
    *<Null safety>*


Iterable&lt;T> whereType
&lt;T>()
_inherited_

<p>Returns a new lazy <code>Iterable</code> with all elements that have type <code>T</code>.</p>
<p>The matching elements have the same order in the returned iterable
as they have in <a href="../../package-collection_collection/UnmodifiableListView/iterator.md">iterator</a>.</p>
<p>This method returns a view of the mapped elements.
Iterating will not cache results, and thus iterating multiple times over
the returned <code>Iterable</code> may yield different results,
if the underlying elements change between iterations.</p>

## Implementation

```dart
Iterable<T> whereType<T>() => WhereTypeIterable<T>(this);
```


