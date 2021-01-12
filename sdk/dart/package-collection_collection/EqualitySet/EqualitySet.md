
# EqualitySet&lt;E> constructor

    *<Null safety>*



EqualitySet&lt;E>([Equality](../../package-collection_collection/Equality-class.md)&lt;E> equality)

<p>Creates a set with equality based on <code>equality</code>.</p>

## Implementation

```dart
EqualitySet(Equality<E> equality)
    : super(LinkedHashSet(
          equals: equality.equals,
          hashCode: equality.hash,
          isValidKey: equality.isValidKey));
```


