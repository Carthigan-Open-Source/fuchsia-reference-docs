
# clear method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/maps.dart#L286)
    *<Null safety>*


void clear
()
_inherited_

<p>This operation is not supported by an unmodifiable map.</p>

## Implementation

```dart
void clear() {
  throw UnsupportedError("Cannot modify unmodifiable map");
}
```


