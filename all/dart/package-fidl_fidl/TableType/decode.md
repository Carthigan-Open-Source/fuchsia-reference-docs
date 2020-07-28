
# decode method


- @override

T decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
T decode(Decoder decoder, int offset) {
  &#47;&#47; Header.
  final int maxOrdinal = decoder.decodeUint64(offset);
  final int data = decoder.decodeUint64(offset + 8);
  switch (data) {
    case kAllocPresent:
      break; &#47;&#47; good
    case kAllocAbsent:
      throw FidlError(&#39;Unexpected null reference&#39;);
    default:
      throw FidlError(&#39;Bad reference encoding&#39;);
  }

  &#47;&#47; Early exit on empty table.
  if (maxOrdinal == 0) {
    return ctor({});
  }

  &#47;&#47; Offsets.
  int envelopeOffset = decoder.claimMemory(maxOrdinal * _kEnvelopeSize);

  &#47;&#47; Envelopes, and fields.
  final Map&lt;int, dynamic&gt; argv = {};
  for (int ordinal = 1; ordinal &lt;= maxOrdinal; ordinal++) {
    final fieldType = members[ordinal];
    final field = _decodeEnvelope(
        decoder, envelopeOffset, _envelopeMode.kAllowUnknown, fieldType);
    if (field != null) argv[ordinal] = field;
    envelopeOffset += _kEnvelopeSize;
  }

  return ctor(argv);
}
```


