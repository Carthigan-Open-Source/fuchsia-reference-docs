
# every method

    *<Null safety>*

- @override

bool every
(bool test(V))
_inherited_

<p>Checks whether every element of this iterable satisfies <code>test</code>.</p>
<p>Checks every element in iteration order, and returns <code>false</code> if
any of them make <code>test</code> return <code>false</code>, otherwise returns <code>true</code>.</p>

## Implementation

```dart
@override
bool every(bool Function(E) test) => _base.every(test);
```


