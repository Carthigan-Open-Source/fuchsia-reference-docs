
# expandIndexed&lt;R> method

    *<Null safety>*


Iterable&lt;R> expandIndexed
&lt;R>(Iterable&lt;R> expend(int index, T element))


<p>Expands each element and index to a number of elements in a new iterable.</p>

## Implementation

```dart
Iterable<R> expandIndexed<R>(
    Iterable<R> Function(int index, T element) expend) sync* {
  var index = 0;
  for (var element in this) {
    yield* expend(index++, element);
  }
}
```


