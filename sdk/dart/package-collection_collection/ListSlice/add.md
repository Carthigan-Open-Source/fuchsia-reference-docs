
# add method

    *<Null safety>*

- @override

void add
(E element)
_override_

<p>Adds <code>value</code> to the end of this list,
extending the length by one.</p>
<p>Throws an <code>UnsupportedError</code> if the list is fixed-length.</p>

## Implementation

```dart
@override
void add(E element) {
  throw UnsupportedError('Cannot add to a fixed-length list');
}
```


