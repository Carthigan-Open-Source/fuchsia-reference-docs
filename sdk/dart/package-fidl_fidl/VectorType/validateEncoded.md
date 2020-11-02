
# validateEncoded method

    *<Null safety>*


void validateEncoded
(int count, int data)



## Implementation

```dart
void validateEncoded(int count, int data) {
  if (data == kAllocAbsent) {
    _throwIfNotNullable(nullable);
    _throwIfNotZero(count);
  } else if (data == kAllocPresent) {
    _throwIfExceedsLimit(count, maybeElementCount);
  } else {
    throw FidlError('Invalid vector encoding: $data.');
  }
}
```


