
# decode method

    *<Null safety>*

- @override

I? decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)
_override_


## Implementation

```dart
@override
I? decode(Decoder decoder, int offset, int depth) =>
    _decodeVector(decoder, element, offset, depth, maybeElementCount);
```


