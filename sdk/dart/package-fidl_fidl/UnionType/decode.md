


# decode method







- @override

T decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
T decode(Decoder decoder, int offset, int depth) {
  T? value =
      _decodeUnion(decoder, offset, depth, members, ctor, flexible, resource);
  if (value == null) {
    throw _notNullable;
  }
  return value;
}
```







