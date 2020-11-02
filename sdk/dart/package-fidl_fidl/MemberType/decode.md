
# decode method

    *<Null safety>*

- @override

T decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int base)
_override_


## Implementation

```dart
@override
T decode(Decoder decoder, int base) {
  return type.decode(decoder, base + offset);
}
```


