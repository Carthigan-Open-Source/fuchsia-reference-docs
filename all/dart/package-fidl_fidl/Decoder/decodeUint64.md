
# decodeUint64 method

    *<Null safety>*


int decodeUint64
(int offset)



## Implementation

```dart
int decodeUint64(int offset) => data.getUint64(offset, Endian.little);
```


