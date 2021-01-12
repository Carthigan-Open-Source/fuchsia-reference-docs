
# union method

    *<Null safety>*

- @override

Set&lt;E> union
(Set&lt;E> other)
_override_

<p>Returns a new set which contains all the elements of <a href="../../package-collection_collection/MapKeySet-class.md">this</a> and <code>other</code>.</p>
<p>That is, the returned set contains all the elements of this <code>Set</code> and all
the elements of <code>other</code>.</p>
<p>Note that the returned set will use the default equality operation, which
may be different than the equality operation <a href="../../package-collection_collection/MapKeySet-class.md">this</a> uses.</p>

## Implementation

```dart
@override
Set<E> union(Set<E> other) => toSet()..addAll(other);
```


