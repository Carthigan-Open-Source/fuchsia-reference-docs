
# decodeBool method

    *<Null safety>*


bool decodeBool
(int offset)



## Implementation

```dart
bool decodeBool(int offset) => data.getInt8(offset) != 0;
```


