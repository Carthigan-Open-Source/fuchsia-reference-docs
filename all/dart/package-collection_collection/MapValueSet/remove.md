
# remove method

    *<Null safety>*

- @override

bool remove
(Object? element)
_override_

<p>Removes <code>value</code> from the set. Returns true if <code>value</code> was
in the set. Returns false otherwise. The method has no effect
if <code>value</code> value was not in the set.</p>

## Implementation

```dart
@override
bool remove(Object? element) {
  if (element is! V) return false;
  var key = _keyForValue(element);

  if (!_baseMap.containsKey(key)) return false;
  _baseMap.remove(key);
  return true;
}
```


