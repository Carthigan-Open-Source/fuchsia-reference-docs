
# StructType&lt;T extends Struct> constructor



const
StructType&lt;T extends Struct>({[int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) inlineSize, [List](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/List-class.html)&lt;[MemberType](../../package-fidl_fidl/MemberType-class.md)> members, [StructFactory](../../package-fidl_fidl/StructFactory.md)&lt;T> ctor})


## Implementation

```dart
const StructType({
  int inlineSize,
  this.members,
  this.ctor,
}) : super(inlineSize: inlineSize);
```


