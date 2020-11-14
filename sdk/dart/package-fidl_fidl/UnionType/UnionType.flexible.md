
# UnionType&lt;T extends XUnion>.flexible constructor

    *<Null safety>*


const
UnionType&lt;T extends XUnion>.flexible({required Map&lt;int, [FidlType](../../package-fidl_fidl/FidlType-class.md)&lt;dynamic, Iterable>> members, required [XUnionFactory](../../package-fidl_fidl/XUnionFactory.md)&lt;T> ctor})


## Implementation

```dart
const UnionType.flexible({required this.members, required this.ctor})
    : flexible = true,
      super(inlineSize: 24);
```


