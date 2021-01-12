
# addAll method

    *<Null safety>*

- @override

void addAll
(Iterable&lt;E> iterable)
_override_

<p>Appends all objects of <code>iterable</code> to the end of this list.</p>
<p>Extends the length of the list by the number of objects in <code>iterable</code>.
Throws an <code>UnsupportedError</code> if this list is fixed-length.</p>

## Implementation

```dart
@override
void addAll(Iterable<E> iterable) {
  throw UnsupportedError('Cannot add to a fixed-length list');
}
```


