
# encodeBool method

    *<Null safety>*


void encodeBool
(bool value, int offset)



## Implementation

```dart
void encodeBool(bool value, int offset) {
  data.setInt8(offset, value ? 1 : 0);
}
```


