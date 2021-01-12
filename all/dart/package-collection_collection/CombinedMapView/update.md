
# update method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/maps.dart#L306)
    *<Null safety>*


V update
(K key, V update(V value), {V ifAbsent()})
_inherited_

<p>This operation is not supported by an unmodifiable map.</p>

## Implementation

```dart
V update(K key, V update(V value), {V Function()? ifAbsent}) {
  throw UnsupportedError("Cannot modify unmodifiable map");
}
```


