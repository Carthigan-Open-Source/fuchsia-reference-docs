
# StructType&lt;T extends Struct> constructor

    *<Null safety>*


const
StructType&lt;T extends Struct>({required int inlineSize, required [StructDecode](../../package-fidl_fidl/StructDecode.md)&lt;T> structDecode})


## Implementation

```dart
const StructType({
  required int inlineSize,
  required this.structDecode,
}) : super(inlineSize: inlineSize);
```


