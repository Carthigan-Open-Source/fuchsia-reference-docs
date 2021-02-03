
# decode method

    *<Null safety>*

- @override

double decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)
_override_


## Implementation

```dart
@override
double decode(Decoder decoder, int offset, int depth) =>
    decoder.decodeFloat64(offset);
```


