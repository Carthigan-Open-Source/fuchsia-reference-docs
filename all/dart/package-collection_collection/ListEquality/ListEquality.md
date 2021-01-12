
# ListEquality&lt;E> constructor

    *<Null safety>*


const
ListEquality&lt;E>([[Equality](../../package-collection_collection/Equality-class.md)&lt;E> elementEquality = const DefaultEquality<Never>()])


## Implementation

```dart
const ListEquality(
    [Equality<E> elementEquality = const DefaultEquality<Never>()])
    : _elementEquality = elementEquality;
```


