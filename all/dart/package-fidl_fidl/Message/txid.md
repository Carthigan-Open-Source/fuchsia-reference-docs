
# txid property



[int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) txid
  



## Implementation

```dart
int get txid =&gt; data.getUint32(kMessageTxidOffset, Endian.little);
```

txid=
([int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) value)  



## Implementation

```dart
set txid(int value) =&gt;
    data.setUint32(kMessageTxidOffset, value, Endian.little);
```

