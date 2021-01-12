
# removeLast method

    *<Null safety>*

- @override

E removeLast
()
_override_

<p>Pops and returns the last object in this list.</p>
<p>The list must not be empty.</p>
<p>Throws an <code>UnsupportedError</code> if this is a fixed-length list.</p>

## Implementation

```dart
@override
E removeLast() {
  throw UnsupportedError('Cannot remove from a fixed-length list');
}
```


