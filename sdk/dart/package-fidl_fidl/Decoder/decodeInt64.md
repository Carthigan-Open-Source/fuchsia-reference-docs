
# decodeInt64 method

    *<Null safety>*


int decodeInt64
(int offset)



## Implementation

```dart
int decodeInt64(int offset) => data.getInt64(offset, Endian.little);
```


