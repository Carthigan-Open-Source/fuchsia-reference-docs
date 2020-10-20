
# encode method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, T value, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, T value, int offset) {
  // Determining max index
  int maxIndex = -1;
  for (int i = 0; i < members.length; i++) {
    final field = value.$field(i);
    if (field != null) {
      maxIndex = i;
    }
  }
  int maxOrdinal = maxIndex + 1;

  // Header.
  encoder
    ..encodeUint64(maxOrdinal, offset)
    ..encodeUint64(kAllocPresent, offset + 8);

  // Sizing
  int envelopeOffset = encoder.alloc(maxOrdinal * _kEnvelopeSize);

  // Envelopes, and fields.
  final unknownDataMap = value.$unknownData;
  final hasUnknownData = unknownDataMap != null;
  for (int i = 0; i <= maxIndex; i++) {
    var field = value.$field(i);
    var fieldType = members[i];
    if (hasUnknownData && fieldType == null) {
      final unknownData = unknownDataMap[i];
      if (unknownData != null) {
        field = unknownData;
        fieldType = UnknownRawDataType(
            unknownData.data.length, unknownData.handles.length);
      }
    }

    final fieldPresent = field != null;
    if (fieldPresent) {
      _encodeEnvelopePresent(encoder, envelopeOffset, field, fieldType);
    } else {
      _encodeEnvelopeAbsent(encoder, envelopeOffset);
    }
    envelopeOffset += _kEnvelopeSize;
  }
}
```


