
# decode method

    *<Null safety>*

- @override

[InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md)&lt;T> decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset)
_override_


## Implementation

```dart
@override
InterfaceRequest<T> decode(Decoder decoder, int offset) =>
    InterfaceRequest<T>(Channel(_decodeHandle(decoder, offset)));
```


