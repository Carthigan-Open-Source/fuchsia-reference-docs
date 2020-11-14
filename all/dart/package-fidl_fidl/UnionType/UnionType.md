
# UnionType&lt;T extends XUnion> constructor

    *<Null safety>*


const
UnionType&lt;T extends XUnion>({required Map&lt;int, [FidlType](../../package-fidl_fidl/FidlType-class.md)&lt;dynamic, Iterable>> members, required [XUnionFactory](../../package-fidl_fidl/XUnionFactory.md)&lt;T> ctor})


## Implementation

```dart
const UnionType({required this.members, required this.ctor})
    : flexible = false,
      super(inlineSize: 24);
```


