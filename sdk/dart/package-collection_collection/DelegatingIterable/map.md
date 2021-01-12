
# map&lt;T> method

    *<Null safety>*

- @override

Iterable&lt;T> map
&lt;T>(T f(E))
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
For example, <a href="../../package-collection_collection/DelegatingIterable/elementAt.md">elementAt</a> may call <code>f</code> only once.</p>

## Implementation

```dart
@override
Iterable<T> map<T>(T Function(E) f) => _base.map(f);
```


