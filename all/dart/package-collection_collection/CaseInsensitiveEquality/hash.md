
# hash method

    *<Null safety>*

- @override

int hash
(String string)
_override_

<p>Get a hashcode of an element.</p>
<p>The hashcode should be compatible with <a href="../../package-collection_collection/CaseInsensitiveEquality/equals.md">equals</a>, so that if
<code>equals(a, b)</code> then <code>hash(a) == hash(b)</code>.</p>

## Implementation

```dart
@override
int hash(String string) => hashIgnoreAsciiCase(string);
```


