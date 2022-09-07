


# decode method







- @override

String decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
String decode(Decoder decoder, int offset, int depth) {
  String? value = _decodeString(decoder, offset, depth);
  if (value == null) {
    throw _notNullable;
  }
  _throwIfExceedsLimit(
      value.length, maybeElementCount, FidlErrorCode.fidlStringTooLong);
  return value;
}
```







