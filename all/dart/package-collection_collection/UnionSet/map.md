
# map&lt;T> method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/set.dart#L120)
    *<Null safety>*


Iterable&lt;T> map
&lt;T>(T f(E element))
_inherited_

<p>Returns a new lazy <code>Iterable</code> with elements that are created by
calling <code>f</code> on each element of this <code>Iterable</code> in iteration order.</p>
<p>This method returns a view of the mapped elements. As long as the
returned <code>Iterable</code> is not iterated over, the supplied function <code>f</code> will
not be invoked. The transformed elements will not be cached. Iterating
multiple times over the returned <code>Iterable</code> will invoke the supplied
function <code>f</code> multiple times on the same element.</p>
<p>Methods on the returned iterable are allowed to omit calling <code>f</code>
on any element where the result isn't needed.
For example, <a href="../../package-collection_collection/UnionSet/elementAt.md">elementAt</a> may call <code>f</code> only once.</p>

## Implementation

```dart
Iterable<T> map<T>(T f(E element)) =>
    EfficientLengthMappedIterable<E, T>(this, f);
```


