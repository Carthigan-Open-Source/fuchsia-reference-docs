
# hash method

    *<Null safety>*

- @override

int hash
(E e)
_override_

<p>Get a hashcode of an element.</p>
<p>The hashcode should be compatible with <a href="../../package-collection_collection/MultiEquality/equals.md">equals</a>, so that if
<code>equals(a, b)</code> then <code>hash(a) == hash(b)</code>.</p>

## Implementation

```dart
@override
int hash(E e) {
  for (var eq in _equalities) {
    if (eq.isValidKey(e)) return eq.hash(e);
  }
  return 0;
}
```


