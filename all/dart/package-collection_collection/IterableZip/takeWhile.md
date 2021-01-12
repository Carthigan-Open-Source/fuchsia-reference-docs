
# takeWhile method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/iterable.dart#L474)
    *<Null safety>*


Iterable&lt;List&lt;T>> takeWhile
(bool test(List&lt;T> value))
_inherited_

<p>Returns a lazy iterable of the leading elements satisfying <code>test</code>.</p>
<p>The filtering happens lazily. Every new iterator of the returned
iterable starts iterating over the elements of <code>this</code>.</p>
<p>The elements can be computed by stepping through <a href="../../package-collection_collection/IterableZip/iterator.md">iterator</a> until an
element is found where <code>test(element)</code> is false. At that point,
the returned iterable stops (its <code>moveNext()</code> returns false).</p>

## Implementation

```dart
Iterable<E> takeWhile(bool test(E value)) {
  return TakeWhileIterable<E>(this, test);
}
```


