
# mapIndexed&lt;R> method

    *<Null safety>*


Iterable&lt;R> mapIndexed
&lt;R>(R convert(int index, T element))


<p>Maps each element and its index to a new value.</p>

## Implementation

```dart
Iterable<R> mapIndexed<R>(R Function(int index, T element) convert) sync* {
  var index = 0;
  for (var element in this) {
    yield convert(index++, element);
  }
}
```


