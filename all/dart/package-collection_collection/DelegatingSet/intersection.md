
# intersection method

    *<Null safety>*

- @override

Set&lt;E> intersection
(Set&lt;Object?> other)
_override_

<p>Returns a new set which is the intersection between this set and <code>other</code>.</p>
<p>That is, the returned set contains all the elements of this <code>Set</code> that
are also elements of <code>other</code> according to <code>other.contains</code>.</p>

## Implementation

```dart
@override
Set<E> intersection(Set<Object?> other) => _base.intersection(other);
```


