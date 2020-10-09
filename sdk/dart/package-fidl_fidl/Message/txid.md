
# txid property



[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) txid
  



## Implementation

```dart
int get txid => data.getUint32(kMessageTxidOffset, Endian.little);
```

txid=
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) value)  



## Implementation

```dart
set txid(int value) =>
    data.setUint32(kMessageTxidOffset, value, Endian.little);
```

