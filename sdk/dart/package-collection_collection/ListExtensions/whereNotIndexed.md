
# whereNotIndexed method

    *<Null safety>*


Iterable&lt;E> whereNotIndexed
(bool test(int index, E element))


<p>The elements whose value and index do not satisfy <code>test</code>.</p>

## Implementation

```dart
Iterable<E> whereNotIndexed(bool Function(int index, E element) test) sync* {
  for (var index = 0; index < length; index++) {
    var element = this[index];
    if (!test(index, element)) yield element;
  }
}
```


