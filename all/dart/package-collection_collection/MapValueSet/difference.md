
# difference method

    *<Null safety>*

- @override

Set&lt;V> difference
(Set&lt;Object?> other)
_override_

<p>Returns a new set with the the elements of <a href="../../package-collection_collection/MapValueSet-class.md">this</a> that are not in <code>other</code>.</p>
<p>That is, the returned set contains all the elements of this <code>Set</code> that are
not elements of <code>other</code> according to <code>other.contains</code>.</p>
<p>Note that the returned set will use the default equality operation, which
may be different than the equality operation <a href="../../package-collection_collection/MapValueSet-class.md">this</a> uses.</p>

## Implementation

```dart
@override
Set<V> difference(Set<Object?> other) =>
    where((element) => !other.contains(element)).toSet();
```


