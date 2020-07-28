
# decode method


- @override

T decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
T decode(Decoder decoder, int offset) {
  final int envelopeOffset = offset + 8;
  final int ordinal = decoder.decodeUint64(offset);
  if (ordinal == 0) {
    if (!nullable) {
      throw FidlError(&#39;Zero xunion ordinal on non-nullable&#39;);
    }
    _decodeEnvelope(
        decoder, envelopeOffset, _envelopeMode.kMustBeAbsent, null);
    return null;
  } else {
    var fieldType = members[ordinal];
    if (fieldType == null &amp;&amp; !flexible)
      throw FidlError(&#39;Bad xunion ordinal: $ordinal&#39;,
          FidlErrorCode.fidlStrictXUnionUnknownField);

    final header = _decodeEnvelopeHeader(decoder, envelopeOffset);
    fieldType ??= UnknownRawDataType(header.numBytes, header.numHandles);
    final field = _decodeEnvelopeContent(
        decoder, _envelopeMode.kDisallowUnknown, header, fieldType);
    if (field == null) throw FidlError(&#39;Bad xunion: missing content&#39;);
    return ctor(ordinal, field);
  }
}
```


