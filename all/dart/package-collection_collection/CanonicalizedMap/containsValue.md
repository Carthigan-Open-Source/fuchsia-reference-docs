
# containsValue method

    *<Null safety>*

- @override

bool containsValue
(Object? value)
_override_

<p>Returns true if this map contains the given <code>value</code>.</p>
<p>Returns true if any of the values in the map are equal to <code>value</code>
according to the <code>==</code> operator.</p>

## Implementation

```dart
@override
bool containsValue(Object? value) =>
    _base.values.any((pair) => pair.value == value);
```


