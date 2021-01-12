
# removeWhere method

    *<Null safety>*

- @override

void removeWhere
(bool test(K key, V value))
_override_

<p>Removes all entries of this map that satisfy the given <code>predicate</code>.</p>

## Implementation

```dart
@override
void removeWhere(bool Function(K key, V value) test) =>
    _base.removeWhere((_, pair) => test(pair.key, pair.value));
```


