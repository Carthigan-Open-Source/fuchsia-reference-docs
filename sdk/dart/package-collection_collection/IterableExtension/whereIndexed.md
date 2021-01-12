
# whereIndexed method

    *<Null safety>*


Iterable&lt;T> whereIndexed
(bool test(int index, T element))


<p>The elements whose value and index satisfies <code>test</code>.</p>

## Implementation

```dart
Iterable<T> whereIndexed(bool Function(int index, T element) test) sync* {
  var index = 0;
  for (var element in this) {
    if (test(index++, element)) yield element;
  }
}
```


