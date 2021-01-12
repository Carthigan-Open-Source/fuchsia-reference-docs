
# forEach method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/maps.dart#L121)
    *<Null safety>*


void forEach
(void action(K key, V value))
_inherited_

<p>Applies <code>f</code> to each key/value pair of the map.</p>
<p>Calling <code>f</code> must not add or remove keys from the map.</p>

## Implementation

```dart
void forEach(void action(K key, V value)) {
  for (K key in keys) {
    action(key, this[key] as V);
  }
}
```


