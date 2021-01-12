
# contains method

    *<Null safety>*

- @override

bool contains
(Object? element)
_override_

<p>Returns true if <code>value</code> is in the set.</p>

## Implementation

```dart
@override
bool contains(Object? element) => _sets.any((set) => set.contains(element));
```


