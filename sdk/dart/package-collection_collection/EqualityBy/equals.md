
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
bool equals(E e1, E e2) =>
    _inner.equals(_comparisonKey(e1), _comparisonKey(e2));
```


