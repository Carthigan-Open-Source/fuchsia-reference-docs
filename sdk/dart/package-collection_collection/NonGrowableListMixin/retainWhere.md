
# retainWhere method

    *<Null safety>*

- @override

void retainWhere
(bool test(E))
_override_

<p>Throws an <code>UnsupportedError</code>;
operations that change the length of the list are disallowed.</p>

## Implementation

```dart
@override
void retainWhere(bool Function(E) test) => _throw();
```


