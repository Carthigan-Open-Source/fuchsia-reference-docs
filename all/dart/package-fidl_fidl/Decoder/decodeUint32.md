
# decodeUint32 method

    *<Null safety>*


int decodeUint32
(int offset)



## Implementation

```dart
int decodeUint32(int offset) => data.getUint32(offset, Endian.little);
```


