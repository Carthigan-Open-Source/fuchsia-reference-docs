
# addEntries method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/map.dart#L258)
    *<Null safety>*


void addEntries
(Iterable&lt;MapEntry&lt;K, V>> newEntries)
_inherited_

<p>Adds all key/value pairs of <code>newEntries</code> to this map.</p>
<p>If a key of <code>newEntries</code> is already in this map,
the corresponding value is overwritten.</p>
<p>The operation is equivalent to doing <code>this[entry.key] = entry.value</code>
for each <code>MapEntry</code> of the iterable.</p>

## Implementation

```dart
void addEntries(Iterable<MapEntry<K, V>> newEntries);
```


