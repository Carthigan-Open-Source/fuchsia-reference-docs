
# addAll method

    *<Null safety>*

- @override

void addAll
(Iterable&lt;E> elements)
_override_

<p>Adds all <code>elements</code> to this Set.</p>
<p>Equivalent to adding each element in <code>elements</code> using <a href="../../package-collection_collection/DelegatingSet/add.md">add</a>,
but some collections may be able to optimize it.</p>

## Implementation

```dart
@override
void addAll(Iterable<E> elements) {
  _base.addAll(elements);
}
```


