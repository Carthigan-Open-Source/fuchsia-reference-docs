
# elementAt method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/set.dart#L270)
    *<Null safety>*


E elementAt
(int index)
_inherited_

<p>Returns the <code>index</code>th element.</p>
<p>The <code>index</code> must be non-negative and less than <a href="../../package-collection_collection/UnionSet/length.md">length</a>.
Index zero represents the first element (so <code>iterable.elementAt(0)</code> is
equivalent to <code>iterable.first</code>).</p>
<p>May iterate through the elements in iteration order, ignoring the
first <code>index</code> elements and then returning the next.
Some iterables may have a more efficient way to find the element.</p>

## Implementation

```dart
E elementAt(int index) {
  ArgumentError.checkNotNull(index, "index");
  RangeError.checkNotNegative(index, "index");
  int elementIndex = 0;
  for (E element in this) {
    if (index == elementIndex) return element;
    elementIndex++;
  }
  throw RangeError.index(index, this, "index", null, elementIndex);
}
```


