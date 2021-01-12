
# EqualityMap&lt;K, V>.from constructor

    *<Null safety>*



EqualityMap&lt;K, V>.from([Equality](../../package-collection_collection/Equality-class.md)&lt;K> equality, Map&lt;K, V> other)

<p>Creates a map with equality based on <code>equality</code> that contains all
key-value pairs of <code>other</code>.</p>
<p>If <code>other</code> has multiple keys that are equivalent according to <code>equality</code>,
the last one reached during iteration takes precedence.</p>

## Implementation

```dart
EqualityMap.from(Equality<K> equality, Map<K, V> other)
    : super(LinkedHashMap(
          equals: equality.equals,
          hashCode: equality.hash,
          isValidKey: equality.isValidKey)) {
  addAll(other);
}
```


