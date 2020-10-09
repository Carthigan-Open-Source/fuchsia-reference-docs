
# decode method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

T decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)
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
    _decodeEnvelope(decoder, envelopeOffset, null, isEmpty: true);
    return null;
  } else {
    final header = _decodeEnvelopeHeader(decoder, envelopeOffset);
    var fieldType = members[ordinal];
    if (fieldType == null) {
      final unknownData = _decodeEnvelopeContent(decoder, header,
          UnknownRawDataType(header.numBytes, header.numHandles), false);
      if (unknownData == null) throw FidlError('Bad xunion: missing content');

      if (!flexible) {
        unknownData.closeHandles();
        throw FidlError('Bad xunion ordinal: $ordinal',
            FidlErrorCode.fidlStrictXUnionUnknownField);
      }
      return ctor(ordinal, unknownData);
    }
    final field = _decodeEnvelopeContent(decoder, header, fieldType, false);
    if (field == null) throw FidlError('Bad xunion: missing content');
    return ctor(ordinal, field);
  }
}
```


