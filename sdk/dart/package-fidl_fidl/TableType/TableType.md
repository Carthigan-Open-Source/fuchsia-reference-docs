
# TableType&lt;T extends Table> constructor

    *<Null safety>*


const
TableType&lt;T extends Table>({int inlineSize, List&lt;[FidlType](../../package-fidl_fidl/FidlType-class.md)> members, [TableFactory](../../package-fidl_fidl/TableFactory.md)&lt;T> ctor})


## Implementation

```dart
const TableType({
  int inlineSize,
  this.members,
  this.ctor,
}) : super(inlineSize: inlineSize);
```


