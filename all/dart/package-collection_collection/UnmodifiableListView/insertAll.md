
# insertAll method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/internal/list.dart#L123)
    *<Null safety>*


void insertAll
(int at, Iterable&lt;E> iterable)
_inherited_

<p>This operation is not supported by an unmodifiable list.</p>

## Implementation

```dart
void insertAll(int at, Iterable<E> iterable) {
  throw new UnsupportedError("Cannot add to an unmodifiable list");
}
```


