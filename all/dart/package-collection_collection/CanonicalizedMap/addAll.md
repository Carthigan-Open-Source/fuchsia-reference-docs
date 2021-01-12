
# addAll method

    *<Null safety>*

- @override

void addAll
(Map&lt;K, V> other)
_override_

<p>Adds all key/value pairs of <code>other</code> to this map.</p>
<p>If a key of <code>other</code> is already in this map, its value is overwritten.</p>
<p>The operation is equivalent to doing <code>this[key] = value</code> for each key
and associated value in other. It iterates over <code>other</code>, which must
therefore not change during the iteration.</p>

## Implementation

```dart
@override
void addAll(Map<K, V> other) {
  other.forEach((key, value) => this[key] = value);
}
```


