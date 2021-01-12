
# operator []= method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/internal/list.dart#L89)
    *<Null safety>*


void operator []=
(int index, E value)
_inherited_

<p>This operation is not supported by an unmodifiable list.</p>

## Implementation

```dart
void operator []=(int index, E value) {
  throw new UnsupportedError("Cannot modify an unmodifiable list");
}
```


