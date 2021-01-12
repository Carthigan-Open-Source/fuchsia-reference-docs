
# DeepCollectionEquality.unordered constructor

    *<Null safety>*


const
DeepCollectionEquality.unordered([[Equality](../../package-collection_collection/Equality-class.md) base = const DefaultEquality<Never>()])

<p>Creates a deep equality on collections where the order of lists and
iterables are not considered important. That is, lists and iterables are
treated as unordered iterables.</p>

## Implementation

```dart
const DeepCollectionEquality.unordered(
    [Equality base = const DefaultEquality<Never>()])
    : _base = base,
      _unordered = true;
```


