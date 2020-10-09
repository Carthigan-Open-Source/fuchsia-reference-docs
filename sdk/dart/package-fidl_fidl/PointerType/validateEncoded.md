
# validateEncoded method



void validateEncoded
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) encoded)



## Implementation

```dart
void validateEncoded(int encoded) {
  if (encoded != kAllocAbsent && encoded != kAllocPresent) {
    throw FidlError('Invalid pointer encoding: $encoded.');
  }
}
```


