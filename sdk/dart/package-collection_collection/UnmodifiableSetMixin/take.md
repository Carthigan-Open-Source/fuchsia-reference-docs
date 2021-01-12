
# take method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/iterable.dart#L460)
    *<Null safety>*


Iterable&lt;E> take
(int count)
_inherited_

<p>Returns a lazy iterable of the <code>count</code> first elements of this iterable.</p>
<p>The returned <code>Iterable</code> may contain fewer than <code>count</code> elements, if <code>this</code>
contains fewer than <code>count</code> elements.</p>
<p>The elements can be computed by stepping through <a href="../../package-collection_collection/UnmodifiableSetMixin/iterator.md">iterator</a> until <code>count</code>
elements have been seen.</p>
<p>The <code>count</code> must not be negative.</p>

## Implementation

```dart
Iterable<E> take(int count) {
  return TakeIterable<E>(this, count);
}
```


