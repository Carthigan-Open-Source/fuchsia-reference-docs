
# equals method

    *<Null safety>*

- @override

bool equals
(String string1, String string2)
_override_

<p>Compare two elements for being equal.</p>
<p>This should be a proper equality relation.</p>

## Implementation

```dart
@override
bool equals(String string1, String string2) =>
    equalsIgnoreAsciiCase(string1, string2);
```


