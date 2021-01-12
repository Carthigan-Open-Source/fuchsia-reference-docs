
# remove method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/maps.dart#L291)
    *<Null safety>*


V remove
(Object? key)
_inherited_

<p>This operation is not supported by an unmodifiable map.</p>

## Implementation

```dart
V remove(Object? key) {
  throw UnsupportedError("Cannot modify unmodifiable map");
}
```


