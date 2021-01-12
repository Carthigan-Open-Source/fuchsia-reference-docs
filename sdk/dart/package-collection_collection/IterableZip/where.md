
# where method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/iterable.dart#L217)
    *<Null safety>*


Iterable&lt;List&lt;T>> where
(bool test(List&lt;T> element))
_inherited_

<p>Returns a new lazy <code>Iterable</code> with all elements that satisfy the
predicate <code>test</code>.</p>
<p>The matching elements have the same order in the returned iterable
as they have in <a href="../../package-collection_collection/IterableZip/iterator.md">iterator</a>.</p>
<p>This method returns a view of the mapped elements.
As long as the returned <code>Iterable</code> is not iterated over,
the supplied function <code>test</code> will not be invoked.
Iterating will not cache results, and thus iterating multiple times over
the returned <code>Iterable</code> may invoke the supplied
function <code>test</code> multiple times on the same element.</p>

## Implementation

```dart
Iterable<E> where(bool test(E element)) => WhereIterable<E>(this, test);
```


