
# decode method


- @override

T decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.10.0-3.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
T decode(Decoder decoder, int offset) {
  final int v = type.decode(decoder, offset);
  if (!values.containsKey(v))
    throw FidlError(
        'Invalid enum value: $v', FidlErrorCode.fidlInvalidEnumValue);
  return ctor(v);
}
```


