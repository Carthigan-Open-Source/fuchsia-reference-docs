
# addEntries method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/maps.dart#L281)
    *<Null safety>*


void addEntries
(Iterable&lt;MapEntry&lt;K, V>> entries)
_inherited_

<p>This operation is not supported by an unmodifiable map.</p>

## Implementation

```dart
void addEntries(Iterable<MapEntry<K, V>> entries) {
  throw UnsupportedError("Cannot modify unmodifiable map");
}
```


