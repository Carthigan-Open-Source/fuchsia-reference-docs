
# isValidKey method

    *<Null safety>*

- @override

bool isValidKey
(Object? object)
_override_

<p>Test whether an object is a valid argument to <a href="../../package-collection_collection/CaseInsensitiveEquality/equals.md">equals</a> and <a href="../../package-collection_collection/CaseInsensitiveEquality/hash.md">hash</a>.</p>
<p>Some implementations may be restricted to only work on specific types
of objects.</p>

## Implementation

```dart
@override
bool isValidKey(Object? object) => object is String;
```


