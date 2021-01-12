
# elementAt method

    *<Null safety>*

- @override

E elementAt
(int index)
_inherited_

<p>Returns the <code>index</code>th element.</p>
<p>The <code>index</code> must be non-negative and less than <a href="../../package-collection_collection/DelegatingIterable/length.md">length</a>.
Index zero represents the first element (so <code>iterable.elementAt(0)</code> is
equivalent to <code>iterable.first</code>).</p>
<p>May iterate through the elements in iteration order, ignoring the
first <code>index</code> elements and then returning the next.
Some iterables may have a more efficient way to find the element.</p>

## Implementation

```dart
@override
E elementAt(int index) => _base.elementAt(index);
```


