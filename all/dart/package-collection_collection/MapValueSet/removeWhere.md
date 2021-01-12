
# removeWhere method

    *<Null safety>*

- @override

void removeWhere
(bool test(V))
_override_

<p>Removes all elements of this set that satisfy <code>test</code>.</p>

## Implementation

```dart
@override
void removeWhere(bool Function(V) test) {
  var toRemove = [];
  _baseMap.forEach((key, value) {
    if (test(value)) toRemove.add(key);
  });
  toRemove.forEach(_baseMap.remove);
}
```


