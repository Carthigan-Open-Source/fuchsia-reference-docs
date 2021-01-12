
# remove method

    *<Null safety>*


bool remove
(Set&lt;E> component)


<p>Removes the contents of <code>component</code> to <a href="../../package-collection_collection/UnionSetController/set.md">set</a>.</p>
<p>If another set in <a href="../../package-collection_collection/UnionSetController-class.md">this</a> has overlapping elements with <code>component</code>, those
elements will remain in <a href="../../package-collection_collection/UnionSetController/set.md">set</a>.</p>

## Implementation

```dart
bool remove(Set<E> component) => _sets.remove(component);
```


