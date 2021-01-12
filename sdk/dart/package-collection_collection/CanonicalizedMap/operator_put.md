
# operator []= method

    *<Null safety>*

- @override

void operator []=
(K key, V value)
_override_

<p>Associates the <code>key</code> with the given <code>value</code>.</p>
<p>If the key was already in the map, its associated value is changed.
Otherwise the key/value pair is added to the map.</p>

## Implementation

```dart
@override
void operator []=(K key, V value) {
  if (!_isValidKey(key)) return;
  _base[_canonicalize(key)] = MapEntry(key, value);
}
```


