
# setRange method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/internal/list.dart#L173)
    *<Null safety>*


void setRange
(int start, int end, Iterable&lt;E> iterable, [int skipCount = 0])
_inherited_

<p>This operation is not supported by an unmodifiable list.</p>

## Implementation

```dart
void setRange(int start, int end, Iterable<E> iterable, [int skipCount = 0]) {
  throw new UnsupportedError("Cannot modify an unmodifiable list");
}
```


