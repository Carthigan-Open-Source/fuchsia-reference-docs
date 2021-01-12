
# insert method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/internal/list.dart#L118)
    *<Null safety>*


void insert
(int index, E element)
_inherited_

<p>This operation is not supported by an unmodifiable list.</p>

## Implementation

```dart
void insert(int index, E element) {
  throw new UnsupportedError("Cannot add to an unmodifiable list");
}
```


