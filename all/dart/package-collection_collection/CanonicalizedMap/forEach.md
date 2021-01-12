
# forEach method

    *<Null safety>*

- @override

void forEach
(void f(K, V))
_override_

<p>Applies <code>f</code> to each key/value pair of the map.</p>
<p>Calling <code>f</code> must not add or remove keys from the map.</p>

## Implementation

```dart
@override
void forEach(void Function(K, V) f) {
  _base.forEach((key, pair) => f(pair.key, pair.value));
}
```


