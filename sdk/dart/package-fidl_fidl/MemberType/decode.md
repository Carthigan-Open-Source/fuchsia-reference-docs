
# decode method

    *<Null safety>*


T decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int base)



## Implementation

```dart
T decode(Decoder decoder, int base) {
  return type.decode(decoder, base + offset);
}
```


