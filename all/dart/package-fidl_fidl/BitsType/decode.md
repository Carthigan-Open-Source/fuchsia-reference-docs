
# decode method

    *<Null safety>*

- @override

T decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)
_override_


## Implementation

```dart
@override
T decode(Decoder decoder, int offset, int depth) {
  return ctor(type.decode(decoder, offset, depth));
}
```


