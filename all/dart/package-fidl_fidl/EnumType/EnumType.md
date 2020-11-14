
# EnumType&lt;T extends Enum> constructor

    *<Null safety>*


const
EnumType&lt;T extends Enum>({required [FidlType](../../package-fidl_fidl/FidlType-class.md)&lt;int, Iterable&lt;int>> type, required Map&lt;int, Null> values, required [EnumFactory](../../package-fidl_fidl/EnumFactory.md)&lt;T> ctor})


## Implementation

```dart
const EnumType({
  required this.type,
  required this.values,
  required this.ctor,
}) : super(inlineSize: 0);
```


