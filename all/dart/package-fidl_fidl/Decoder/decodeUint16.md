
# decodeUint16 method

    *<Null safety>*


int decodeUint16
(int offset)



## Implementation

```dart
int decodeUint16(int offset) => data.getUint16(offset, Endian.little);
```


