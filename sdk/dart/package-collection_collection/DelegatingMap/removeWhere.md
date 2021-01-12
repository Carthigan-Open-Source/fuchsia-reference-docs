
# removeWhere method

    *<Null safety>*

- @override

void removeWhere
(bool test(K, V))
_override_

<p>Removes all entries of this map that satisfy the given <code>predicate</code>.</p>

## Implementation

```dart
@override
void removeWhere(bool Function(K, V) test) => _base.removeWhere(test);
```


