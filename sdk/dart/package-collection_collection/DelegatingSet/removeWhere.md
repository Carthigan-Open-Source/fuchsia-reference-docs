
# removeWhere method

    *<Null safety>*

- @override

void removeWhere
(bool test(E))
_override_

<p>Removes all elements of this set that satisfy <code>test</code>.</p>

## Implementation

```dart
@override
void removeWhere(bool Function(E) test) {
  _base.removeWhere(test);
}
```


