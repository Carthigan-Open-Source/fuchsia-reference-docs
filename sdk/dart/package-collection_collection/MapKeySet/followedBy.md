
# followedBy method

    *<Null safety>*

- @override

Iterable&lt;E> followedBy
(Iterable&lt;E> other)
_inherited_

<p>Returns the lazy concatentation of this iterable and <code>other</code>.</p>
<p>The returned iterable will provide the same elements as this iterable,
and, after that, the elements of <code>other</code>, in the same order as in the
original iterables.</p>

## Implementation

```dart
@override
Iterable<E> followedBy(Iterable<E> other) => _base.followedBy(other);
```


