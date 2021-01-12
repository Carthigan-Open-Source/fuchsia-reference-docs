
# addEntries method

    *<Null safety>*

- @override

void addEntries
(Iterable&lt;MapEntry&lt;K, V>> entries)
_override_

<p>Adds all key/value pairs of <code>newEntries</code> to this map.</p>
<p>If a key of <code>newEntries</code> is already in this map,
the corresponding value is overwritten.</p>
<p>The operation is equivalent to doing <code>this[entry.key] = entry.value</code>
for each <code>MapEntry</code> of the iterable.</p>

## Implementation

```dart
@override
void addEntries(Iterable<MapEntry<K, V>> entries) => _base.addEntries(entries
    .map((e) => MapEntry(_canonicalize(e.key), MapEntry(e.key, e.value))));
```


