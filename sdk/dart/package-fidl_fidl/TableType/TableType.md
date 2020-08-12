
# TableType&lt;T extends Table> constructor



const
TableType&lt;T extends Table>({[int](https://api.dart.dev/dev/2.10.0-3.0.dev/dart-core/int-class.html) inlineSize, [Map](https://api.dart.dev/dev/2.10.0-3.0.dev/dart-core/Map-class.html)&lt;[int](https://api.dart.dev/dev/2.10.0-3.0.dev/dart-core/int-class.html), [FidlType](../../package-fidl_fidl/FidlType-class.md)> members, [TableFactory](../../package-fidl_fidl/TableFactory.md)&lt;T> ctor})


## Implementation

```dart
const TableType({
  int inlineSize,
  this.members,
  this.ctor,
}) : super(inlineSize: inlineSize);
```


