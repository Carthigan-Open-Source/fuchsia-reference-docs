
# remove method

    *<Null safety>*

- @override

V? remove
(Object? key)
_override_

<p>Removes <code>key</code> and its associated value, if present, from the map.</p>
<p>Returns the value associated with <code>key</code> before it was removed.
Returns <code>null</code> if <code>key</code> was not in the map.</p>
<p>Note that values can be <code>null</code> and a returned <code>null</code> value doesn't
always mean that the key was absent.</p>

## Implementation

```dart
@override
V? remove(Object? key) {
  if (!_isValidKey(key)) return null;
  var pair = _base.remove(_canonicalize(key as K));
  return pair?.value;
}
```


