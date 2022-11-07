


# txid property








int txid
  
_inherited_






## Implementation

```dart
int get txid => data.getUint32(kMessageTxidOffset, Endian.little);
```




txid=
(int value)  







## Implementation

```dart
set txid(int value) =>
    data.setUint32(kMessageTxidOffset, value, Endian.little);
```







