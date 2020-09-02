
# decode method


- @override

T decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
T decode(Decoder decoder, int offset) {
  final int envelopeOffset = offset + 8;
  final int ordinal = decoder.decodeUint64(offset);
  if (ordinal == 0) {
    if (!nullable) {
      throw FidlError('Zero xunion ordinal on non-nullable');
    }
    _decodeEnvelope(
        decoder, envelopeOffset, _envelopeMode.kMustBeAbsent, null);
    return null;
  } else {
    var fieldType = members[ordinal];
    if (fieldType == null && !flexible)
      throw FidlError('Bad xunion ordinal: $ordinal',
          FidlErrorCode.fidlStrictXUnionUnknownField);

    final header = _decodeEnvelopeHeader(decoder, envelopeOffset);
    fieldType ??= UnknownRawDataType(header.numBytes, header.numHandles);
    final field = _decodeEnvelopeContent(
        decoder, _envelopeMode.kDisallowUnknown, header, fieldType);
    if (field == null) throw FidlError('Bad xunion: missing content');
    return ctor(ordinal, field);
  }
}
```


