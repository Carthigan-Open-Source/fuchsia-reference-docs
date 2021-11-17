


# decodeBool method








bool decodeBool
(int offset)








## Implementation

```dart
bool decodeBool(int offset) {
  if (data.getUint8(offset) > 1) {
    throw FidlError('Invalid boolean', FidlErrorCode.fidlInvalidBoolean);
  }
  return data.getUint8(offset) == 1;
}
```







