
# putIfAbsent method

    *<Null safety>*

- @override

V putIfAbsent
(K key, V ifAbsent())
_override_

<p>Throws an <code>UnsupportedError</code>;
operations that change the map are disallowed.</p>

## Implementation

```dart
@override
V putIfAbsent(K key, V Function() ifAbsent) => _throw();
```


