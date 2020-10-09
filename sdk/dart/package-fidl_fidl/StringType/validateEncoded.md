
# validateEncoded method



void validateEncoded
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) size, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) data)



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


