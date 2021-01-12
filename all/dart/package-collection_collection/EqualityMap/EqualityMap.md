
# EqualityMap&lt;K, V> constructor

    *<Null safety>*



EqualityMap&lt;K, V>([Equality](../../package-collection_collection/Equality-class.md)&lt;K> equality)

<p>Creates a map with equality based on <code>equality</code>.</p>

## Implementation

```dart
EqualityMap(Equality<K> equality)
    : super(LinkedHashMap(
          equals: equality.equals,
          hashCode: equality.hash,
          isValidKey: equality.isValidKey));
```


