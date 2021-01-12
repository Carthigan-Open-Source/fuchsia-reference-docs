
# whereNotIndexed method

    *<Null safety>*


Iterable&lt;T> whereNotIndexed
(bool test(int index, T element))


<p>The elements whose value and index do not satisfy <code>test</code>.</p>

## Implementation

```dart
Iterable<T> whereNotIndexed(bool Function(int index, T element) test) sync* {
  var index = 0;
  for (var element in this) {
    if (!test(index++, element)) yield element;
  }
}
```


