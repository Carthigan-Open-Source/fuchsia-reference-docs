
# expandIndexed&lt;R> method

    *<Null safety>*


Iterable&lt;R> expandIndexed
&lt;R>(Iterable&lt;R> expand(int index, E element))


<p>Expands each element and index to a number of elements in a new iterable.</p>
<p>Like <code>Iterable.expand</code> except that the callback function is supplied with
both the index and the element.</p>

## Implementation

```dart
Iterable<R> expandIndexed<R>(
    Iterable<R> Function(int index, E element) expand) sync* {
  for (var index = 0; index < length; index++) {
    yield* expand(index, this[index]);
  }
}
```


