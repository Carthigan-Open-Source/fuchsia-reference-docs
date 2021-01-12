
# clear method

    *<Null safety>*

- @override

void clear
()
_override_

<p>Removes all objects from this list;
the length of the list becomes zero.</p>
<p>Throws an <code>UnsupportedError</code>, and retains all objects, if this
is a fixed-length list.</p>

## Implementation

```dart
@override
void clear() {
  throw UnsupportedError('Cannot clear a fixed-length list');
}
```


