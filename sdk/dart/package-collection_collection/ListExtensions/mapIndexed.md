
# mapIndexed&lt;R> method

    *<Null safety>*


Iterable&lt;R> mapIndexed
&lt;R>(R convert(int index, E element))


<p>Maps each element and its index to a new value.</p>

## Implementation

```dart
Iterable<R> mapIndexed<R>(R Function(int index, E element) convert) sync* {
  for (var index = 0; index < length; index++) {
    yield convert(index, this[index]);
  }
}
```


