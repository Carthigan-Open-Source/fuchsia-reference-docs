
# intersection method

    *<Null safety>*

- @override

Set&lt;V> intersection
(Set&lt;Object?> other)
_override_

<p>Returns a new set which is the intersection between <a href="../../package-collection_collection/MapValueSet-class.md">this</a> and <code>other</code>.</p>
<p>That is, the returned set contains all the elements of this <code>Set</code> that are
also elements of <code>other</code> according to <code>other.contains</code>.</p>
<p>Note that the returned set will use the default equality operation, which
may be different than the equality operation <a href="../../package-collection_collection/MapValueSet-class.md">this</a> uses.</p>

## Implementation

```dart
@override
Set<V> intersection(Set<Object?> other) => where(other.contains).toSet();
```


