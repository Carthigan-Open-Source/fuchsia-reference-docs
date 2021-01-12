
# containsKey method

    *<Null safety>*

- @override

bool containsKey
(Object? key)
_override_

<p>Returns true if this map contains the given <code>key</code>.</p>
<p>Returns true if any of the keys in the map are equal to <code>key</code>
according to the equality used by the map.</p>

## Implementation

```dart
@override
bool containsKey(Object? key) {
  if (!_isValidKey(key)) return false;
  return _base.containsKey(_canonicalize(key as K));
}
```


