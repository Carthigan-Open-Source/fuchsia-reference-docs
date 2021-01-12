
# clear method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/internal/list.dart#L158)
    *<Null safety>*


void clear
()
_inherited_

<p>This operation is not supported by an unmodifiable list.</p>

## Implementation

```dart
void clear() {
  throw new UnsupportedError("Cannot clear an unmodifiable list");
}
```


