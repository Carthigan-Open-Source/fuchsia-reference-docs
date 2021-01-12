
# removeWhere method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/internal/list.dart#L138)
    *<Null safety>*


void removeWhere
(bool test(E element))
_inherited_

<p>This operation is not supported by an unmodifiable list.</p>

## Implementation

```dart
void removeWhere(bool test(E element)) {
  throw new UnsupportedError("Cannot remove from an unmodifiable list");
}
```


