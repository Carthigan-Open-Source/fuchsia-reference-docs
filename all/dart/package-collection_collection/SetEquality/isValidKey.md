
# isValidKey method

    *<Null safety>*

- @override

bool isValidKey
(Object? o)
_override_

<p>Test whether an object is a valid argument to <a href="../../package-collection_collection/SetEquality/equals.md">equals</a> and <a href="../../package-collection_collection/SetEquality/hash.md">hash</a>.</p>
<p>Some implementations may be restricted to only work on specific types
of objects.</p>

## Implementation

```dart
@override
bool isValidKey(Object? o) => o is Set<E>;
```


