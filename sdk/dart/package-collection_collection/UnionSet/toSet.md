
# toSet method

    *<Null safety>*

- @override

Set&lt;E> toSet
()
_override_

<p>Creates a <code>Set</code> with the same elements and behavior as this <code>Set</code>.</p>
<p>The returned set behaves the same as this set
with regard to adding and removing elements.
It initially contains the same elements.
If this set specifies an ordering of the elements,
the returned set will have the same order.</p>

## Implementation

```dart
@override
Set<E> toSet() => <E>{for (var set in _sets) ...set};
```


