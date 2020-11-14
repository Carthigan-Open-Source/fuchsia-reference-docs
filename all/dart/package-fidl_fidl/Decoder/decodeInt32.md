
# decodeInt32 method

    *<Null safety>*


int decodeInt32
(int offset)



## Implementation

```dart
int decodeInt32(int offset) => data.getInt32(offset, Endian.little);
```


