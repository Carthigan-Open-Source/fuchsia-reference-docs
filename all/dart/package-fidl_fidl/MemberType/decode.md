
# decode method

    *<Null safety>*


T decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int base, int depth)



## Implementation

```dart
T decode(Decoder decoder, int base, int depth) {
  return type.decode(decoder, base + offset, depth);
}
```


