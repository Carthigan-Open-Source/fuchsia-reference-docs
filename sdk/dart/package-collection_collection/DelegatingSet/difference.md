
# difference method

    *<Null safety>*

- @override

Set&lt;E> difference
(Set&lt;Object?> other)
_override_

<p>Returns a new set with the elements of this that are not in <code>other</code>.</p>
<p>That is, the returned set contains all the elements of this <code>Set</code> that
are not elements of <code>other</code> according to <code>other.contains</code>.</p>

## Implementation

```dart
@override
Set<E> difference(Set<Object?> other) => _base.difference(other);
```


