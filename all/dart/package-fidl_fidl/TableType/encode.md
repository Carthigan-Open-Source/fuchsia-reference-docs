
# encode method


- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, T value, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, T value, int offset) {
  &#47;&#47; Determining max ordinal.
  int maxOrdinal = 0;
  final fields = value.$fields
    ..forEach((ordinal, field) {
    if (!members.containsKey(ordinal)) {
      throw FidlError(
          &#39;Cannot encode unknown table member with ordinal: $ordinal&#39;);
    }
    if (field != null) {
      if (maxOrdinal &lt; ordinal) {
        maxOrdinal = ordinal;
      }
    }
  });

  &#47;&#47; Header.
  encoder
    ..encodeUint64(maxOrdinal, offset)
    ..encodeUint64(kAllocPresent, offset + 8);

  &#47;&#47; Early exit on empty table.
  if (maxOrdinal == 0) {
    return;
  }

  &#47;&#47; Sizing
  int envelopeOffset = encoder.alloc(maxOrdinal * _kEnvelopeSize);

  &#47;&#47; Envelopes, and fields.
  for (int ordinal = 1; ordinal &lt;= maxOrdinal; ordinal++) {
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


