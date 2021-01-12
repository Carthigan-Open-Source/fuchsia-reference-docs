
# retainWhere method

    *<Null safety>*

- @override

void retainWhere
(bool test(E))
_override_

<p>Removes all elements of this set that fail to satisfy <code>test</code>.</p>

## Implementation

```dart
@override
void retainWhere(bool Function(E) test) {
  _base.retainWhere(test);
}
```


