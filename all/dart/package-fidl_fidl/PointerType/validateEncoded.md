
# validateEncoded method

    *<Null safety>*


void validateEncoded
(int encoded)



## Implementation

```dart
void validateEncoded(int encoded) {
  if (encoded != kAllocAbsent && encoded != kAllocPresent) {
    throw FidlError('Invalid pointer encoding: $encoded.');
  }
}
```


