


# encodeMessageHeader method








void encodeMessageHeader
(int ordinal, int txid)








## Implementation

```dart
void encodeMessageHeader(int ordinal, int txid) {
  alloc(kMessageHeaderSize, 0);
  encodeUint32(txid, kMessageTxidOffset);
  encodeUint8(kWireFormatV2FlagMask, kMessageFlagOffset);
  encodeUint8(0, kMessageFlagOffset + 1);
  encodeUint8(0, kMessageFlagOffset + 2);
  encodeUint8(kMagicNumberInitial, kMessageMagicOffset);
  encodeUint64(ordinal, kMessageOrdinalOffset);
}
```







