
# TableType&lt;T extends Table> constructor



const
TableType&lt;T extends Table>({[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) inlineSize, [List](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/List-class.html)&lt;[FidlType](../../package-fidl_fidl/FidlType-class.md)> members, [TableFactory](../../package-fidl_fidl/TableFactory.md)&lt;T> ctor})


## Implementation

```dart
const TableType({
  int inlineSize,
  this.members,
  this.ctor,
}) : super(inlineSize: inlineSize);
```


