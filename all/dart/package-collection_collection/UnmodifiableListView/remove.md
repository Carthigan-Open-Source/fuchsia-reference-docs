
# remove method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/internal/list.dart#L133)
    *<Null safety>*


bool remove
(Object? element)
_inherited_

<p>This operation is not supported by an unmodifiable list.</p>

## Implementation

```dart
bool remove(Object? element) {
  throw new UnsupportedError("Cannot remove from an unmodifiable list");
}
```


