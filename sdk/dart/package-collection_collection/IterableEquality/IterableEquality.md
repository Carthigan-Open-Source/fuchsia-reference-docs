
# IterableEquality&lt;E> constructor

    *<Null safety>*


const
IterableEquality&lt;E>([[Equality](../../package-collection_collection/Equality-class.md)&lt;E> elementEquality = const DefaultEquality<Never>()])


## Implementation

```dart
const IterableEquality(
    [Equality<E> elementEquality = const DefaultEquality<Never>()])
    : _elementEquality = elementEquality;
```


