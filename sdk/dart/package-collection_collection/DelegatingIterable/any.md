
# any method

    *<Null safety>*

- @override

bool any
(bool test(E))
_inherited_

<p>Checks whether any element of this iterable satisfies <code>test</code>.</p>
<p>Checks every element in iteration order, and returns <code>true</code> if
any of them make <code>test</code> return <code>true</code>, otherwise returns false.</p>

## Implementation

```dart
@override
bool any(bool Function(E) test) => _base.any(test);
```


