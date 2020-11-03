
# validateEncoded method

    *<Null safety>*


void validateEncoded
(int size, int data)



## Implementation

```dart
void validateEncoded(int size, int data) {
  if (data == kAllocAbsent) {
    _throwIfNotNullable(nullable);
    _throwIfNotZero(size);
  } else if (data == kAllocPresent) {
    _throwIfExceedsLimit(size, maybeElementCount);
  } else {
    throw FidlError('Invalid string encoding: $data.');
  }
}
```


