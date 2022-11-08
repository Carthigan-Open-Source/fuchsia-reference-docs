


# decode method







- @override

[TransportErr](../../package-fidl_fidl/TransportErr.md) decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
TransportErr decode(Decoder decoder, int offset, int depth) {
  int ordinal = Int32Type().decode(decoder, offset, depth);
  switch (ordinal) {
    case -2:
      return TransportErr.unknownMethod;
    default:
      throw FidlError('Invalid TransportErr value $ordinal',
          FidlErrorCode.fidlInvalidEnumValue);
  }
}
```







