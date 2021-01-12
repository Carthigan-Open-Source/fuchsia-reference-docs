
# EqualitySet&lt;E>.from constructor

    *<Null safety>*



EqualitySet&lt;E>.from([Equality](../../package-collection_collection/Equality-class.md)&lt;E> equality, Iterable&lt;E> other)

<p>Creates a set with equality based on <code>equality</code> that contains all
elements in <code>other</code>.</p>
<p>If <code>other</code> has multiple values that are equivalent according to
<code>equality</code>, the first one reached during iteration takes precedence.</p>

## Implementation

```dart
EqualitySet.from(Equality<E> equality, Iterable<E> other)
    : super(LinkedHashSet(
          equals: equality.equals,
          hashCode: equality.hash,
          isValidKey: equality.isValidKey)) {
  addAll(other);
}
```


