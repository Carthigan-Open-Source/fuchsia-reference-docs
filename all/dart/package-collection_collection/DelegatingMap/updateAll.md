
# updateAll method

    *<Null safety>*

- @override

void updateAll
(V update(K, V))
_override_

<p>Updates all values.</p>
<p>Iterates over all entries in the map and updates them with the result
of invoking <code>update</code>.</p>

## Implementation

```dart
@override
void updateAll(V Function(K, V) update) => _base.updateAll(update);
```


