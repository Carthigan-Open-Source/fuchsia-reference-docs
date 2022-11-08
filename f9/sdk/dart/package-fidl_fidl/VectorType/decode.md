


# decode method







- @override

I decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
I decode(Decoder decoder, int offset, int depth) {
  I? value =
      _decodeVector<T, I>(decoder, element, offset, depth, maybeElementCount);
  if (value == null) {
    throw _notNullable;
  }
  return value;
}
```







