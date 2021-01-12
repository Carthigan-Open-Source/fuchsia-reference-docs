
# addAll method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/maps.dart#L276)
    *<Null safety>*


void addAll
(Map&lt;K, V> other)
_inherited_

<p>This operation is not supported by an unmodifiable map.</p>

## Implementation

```dart
void addAll(Map<K, V> other) {
  throw UnsupportedError("Cannot modify unmodifiable map");
}
```


