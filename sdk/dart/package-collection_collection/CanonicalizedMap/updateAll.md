
# updateAll method

    *<Null safety>*

- @override

void updateAll
(V update(K key, V value))
_override_

<p>Updates all values.</p>
<p>Iterates over all entries in the map and updates them with the result
of invoking <code>update</code>.</p>

## Implementation

```dart
@override
void updateAll(V Function(K key, V value) update) =>
    _base.updateAll((_, pair) {
      var value = pair.value;
      var key = pair.key;
      var newValue = update(key, value);
      if (identical(value, newValue)) return pair;
      return MapEntry(key, newValue);
    });
```


