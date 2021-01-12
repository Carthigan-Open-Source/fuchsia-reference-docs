
# add method

    *<Null safety>*


void add
(Set&lt;E> component)


<p>Adds the contents of <code>component</code> to <a href="../../package-collection_collection/UnionSetController/set.md">set</a>.</p>
<p>If the contents of <code>component</code> change over time, <a href="../../package-collection_collection/UnionSetController/set.md">set</a> will change
accordingly.</p>

## Implementation

```dart
void add(Set<E> component) {
  _sets.add(component);
}
```


