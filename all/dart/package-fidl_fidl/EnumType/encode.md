
# encode method


- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, T value, [int](https://api.dart.dev/dev/2.10.0-3.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, T value, int offset) {
  // TODO(fxb/8008): Use _throwIfNotNullable instead once null enums are disallowed
  if (value == null)
    throw FidlError('Invalid enum value', FidlErrorCode.fidlInvalidEnumValue);
  final int v = value.$value;
  if (!values.containsKey(v))
    throw FidlError(
        'Invalid enum value: $v', FidlErrorCode.fidlInvalidEnumValue);
  type.encode(encoder, v, offset);
}
```


