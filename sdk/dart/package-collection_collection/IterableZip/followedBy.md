
# followedBy method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/iterable.dart#L179)
    *<Null safety>*


Iterable&lt;List&lt;T>> followedBy
(Iterable&lt;List&lt;T>> other)
_inherited_

<p>Returns the lazy concatentation of this iterable and <code>other</code>.</p>
<p>The returned iterable will provide the same elements as this iterable,
and, after that, the elements of <code>other</code>, in the same order as in the
original iterables.</p>

## Implementation

```dart
Iterable<E> followedBy(Iterable<E> other) {
  var self = this; // TODO(lrn): Remove when we can promote `this`.
  if (self is EfficientLengthIterable<E>) {
    return FollowedByIterable<E>.firstEfficient(self, other);
  }
  return FollowedByIterable<E>(this, other);
}
```


