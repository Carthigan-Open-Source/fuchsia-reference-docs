
# decode method

    *<Null safety>*

- @override

int decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)
_override_


## Implementation

```dart
@override
int decode(Decoder decoder, int offset, int depth) =>
    decoder.decodeUint64(offset);
```


