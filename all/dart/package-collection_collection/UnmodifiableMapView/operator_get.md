
# operator [] method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/maps.dart#L328)
    *<Null safety>*


V? operator []
(Object? key)
_inherited_

<p>Returns the value for the given <code>key</code> or null if <code>key</code> is not in the map.</p>
<p>Some maps allow keys to have <code>null</code> as a value.
For those maps, a lookup using this operator cannot distinguish between a
key not being in the map and the key having a <code>null</code> value.
Methods like <a href="../../package-collection_collection/UnmodifiableMapView/containsKey.md">containsKey</a> or <a href="../../package-collection_collection/UnmodifiableMapView/putIfAbsent.md">putIfAbsent</a> can be used if the distinction
is important.</p>

## Implementation

```dart
V? operator [](Object? key) => _map[key];
```


