
# NullableVectorType&lt;T, I extends Iterable&lt;T>> constructor

    *<Null safety>*


const
NullableVectorType&lt;T, I extends Iterable&lt;T>>({required [FidlType](../../package-fidl_fidl/FidlType-class.md)&lt;T, I> element, required int? maybeElementCount})


## Implementation

```dart
const NullableVectorType({
  required this.element,
  required this.maybeElementCount,
}) : super(inlineSize: 16);
```


