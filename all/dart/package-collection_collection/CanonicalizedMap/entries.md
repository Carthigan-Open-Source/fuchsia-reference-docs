
# entries property

    *<Null safety>*


Iterable&lt;MapEntry&lt;K, V>> entries
  
_override_

<p>The map entries of <a href="../../package-collection_collection/CanonicalizedMap-class.md">this</a>.</p>

## Implementation

```dart
@override
Iterable<MapEntry<K, V>> get entries =>
    _base.entries.map((e) => MapEntry(e.value.key, e.value.value));
```


