
# followedBy method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L80)
    *<Null safety>*


Iterable&lt;E> followedBy
(Iterable&lt;E> other)
_inherited_

<p>Returns the lazy concatentation of this iterable and <code>other</code>.</p>
<p>The returned iterable will provide the same elements as this iterable,
and, after that, the elements of <code>other</code>, in the same order as in the
original iterables.</p>

## Implementation

```dart
Iterable<E> followedBy(Iterable<E> other) =>
    FollowedByIterable<E>.firstEfficient(this, other);
```


