
# TableType&lt;T extends Table> constructor

    *<Null safety>*


const
TableType&lt;T extends Table>({required int inlineSize, required List&lt;[FidlType](../../package-fidl_fidl/FidlType-class.md)&lt;dynamic, Iterable>?> members, required [TableFactory](../../package-fidl_fidl/TableFactory.md)&lt;T> ctor, required bool resource})


## Implementation

```dart
const TableType({
  required int inlineSize,
  required this.members,
  required this.ctor,
  required this.resource,
}) : super(inlineSize: inlineSize);
```


