
# lookup method

    *<Null safety>*

- @override

E lookup
(Object? element)
_override_

<p>Throws an <code>UnsupportedError</code> since there's no corresponding method for
<code>Map</code>s.</p>

## Implementation

```dart
@override
E lookup(Object? element) =>
    throw UnsupportedError("MapKeySet doesn't support lookup().");
```


