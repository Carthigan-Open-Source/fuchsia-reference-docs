
# validateEncoded method



void validateEncoded
([int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) count, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) data)



## Implementation

```dart
void validateEncoded(int count, int data) {
  if (data == kAllocAbsent) {
    _throwIfNotNullable(nullable);
    _throwIfNotZero(count);
  } else if (data == kAllocPresent) {
    _throwIfExceedsLimit(count, maybeElementCount);
  } else {
    throw FidlError(&#39;Invalid vector encoding: $data.&#39;);
  }
}
```


