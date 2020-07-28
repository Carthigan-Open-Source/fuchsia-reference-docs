
# validateEncoded method



void validateEncoded
([int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) encoded)



## Implementation

```dart
void validateEncoded(int encoded) {
  if (encoded != kAllocAbsent &amp;&amp; encoded != kAllocPresent) {
    throw FidlError(&#39;Invalid pointer encoding: $encoded.&#39;);
  }
}
```


