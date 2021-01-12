
# equals method

    *<Null safety>*

- @override

bool equals
(E e1, E e2)
_override_

<p>Compare two elements for being equal.</p>
<p>This should be a proper equality relation.</p>

## Implementation

```dart
@override
bool equals(E e1, E e2) {
  for (var eq in _equalities) {
    if (eq.isValidKey(e1)) return eq.isValidKey(e2) && eq.equals(e1, e2);
  }
  return false;
}
```


