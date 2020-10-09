
# encodeMessageHeader method



void encodeMessageHeader
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) ordinal, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) txid)



## Implementation

```dart
void encodeMessageHeader(int ordinal, int txid) {
  alloc(kMessageHeaderSize);
  encodeUint32(txid, kMessageTxidOffset);
  encodeUint8(_kUnionAsXUnionFlag, kMessageFlagOffset);
  encodeUint8(0, kMessageFlagOffset + 1);
  encodeUint8(0, kMessageFlagOffset + 2);
  encodeUint8(kMagicNumberInitial, kMessageMagicOffset);
  encodeUint64(ordinal, kMessageOrdinalOffset);
}
```


