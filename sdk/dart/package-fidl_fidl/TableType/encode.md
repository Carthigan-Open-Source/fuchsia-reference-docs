
# encode method


- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, T value, [int](https://api.dart.dev/dev/2.10.0-3.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, T value, int offset) {
  // Determining max ordinal.
  int maxOrdinal = 0;
  final fields = value.$fields
    ..forEach((ordinal, field) {
      if (!members.containsKey(ordinal)) {
        throw FidlError(
            'Cannot encode unknown table member with ordinal: $ordinal');
      }
      if (field != null) {
        if (maxOrdinal < ordinal) {
          maxOrdinal = ordinal;
        }
      }
    });

  // Header.
  encoder
    ..encodeUint64(maxOrdinal, offset)
    ..encodeUint64(kAllocPresent, offset + 8);

  // Early exit on empty table.
  if (maxOrdinal == 0) {
    return;
  }

  // Sizing
  int envelopeOffset = encoder.alloc(maxOrdinal * _kEnvelopeSize);

  // Envelopes, and fields.
  for (int ordinal = 1; ordinal <= maxOrdinal; ordinal++) {
    final field = fields[ordinal];
    final fieldPresent = field != null;
    if (fieldPresent) {
      final fieldType = members[ordinal];
      _encodeEnvelopePresent(encoder, envelopeOffset, field, fieldType);
    } else {
      _encodeEnvelopeAbsent(encoder, envelopeOffset);
    }
    envelopeOffset += _kEnvelopeSize;
  }
}
```


