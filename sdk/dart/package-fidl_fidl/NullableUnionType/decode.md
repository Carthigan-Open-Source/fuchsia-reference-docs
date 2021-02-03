
# decode method

    *<Null safety>*

- @override

T? decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)
_override_


## Implementation

```dart
@override
T? decode(Decoder decoder, int offset, int depth) =>
    _decodeUnion(decoder, offset, depth, members, ctor, flexible, resource);
```


