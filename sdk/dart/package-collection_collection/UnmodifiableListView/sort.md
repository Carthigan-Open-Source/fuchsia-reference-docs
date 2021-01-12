
# sort method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/internal/list.dart#L148)
    *<Null safety>*


void sort
([Comparator&lt;E>? compare])
_inherited_

<p>This operation is not supported by an unmodifiable list.</p>

## Implementation

```dart
void sort([Comparator<E>? compare]) {
  throw new UnsupportedError("Cannot modify an unmodifiable list");
}
```


