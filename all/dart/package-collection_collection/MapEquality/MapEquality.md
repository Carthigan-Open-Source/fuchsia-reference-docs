
# MapEquality&lt;K, V> constructor

    *<Null safety>*


const
MapEquality&lt;K, V>({[Equality](../../package-collection_collection/Equality-class.md)&lt;K> keys: const DefaultEquality<Never>(), [Equality](../../package-collection_collection/Equality-class.md)&lt;V> values: const DefaultEquality<Never>()})


## Implementation

```dart
const MapEquality(
    {Equality<K> keys = const DefaultEquality<Never>(),
    Equality<V> values = const DefaultEquality<Never>()})
    : _keyEquality = keys,
      _valueEquality = values;
```


