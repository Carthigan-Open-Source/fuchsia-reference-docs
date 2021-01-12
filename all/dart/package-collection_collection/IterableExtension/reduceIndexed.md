
# reduceIndexed method

    *<Null safety>*


T reduceIndexed
(T combine(int index, T previous, T element))


<p>Combine the elements with each other and the current index.</p>
<p>Calls <code>combine</code> for each element except the first.
The call passes the index of the current element, the result of the
previous call, or the first element for the first call, and
the current element.</p>
<p>Returns the result of the last call, or the first element if
there is only one element.
There must be at least one element.</p>

## Implementation

```dart
T reduceIndexed(T Function(int index, T previous, T element) combine) {
  var iterator = this.iterator;
  if (!iterator.moveNext()) {
    throw StateError('no elements');
  }
  var index = 1;
  var result = iterator.current;
  while (iterator.moveNext()) {
    result = combine(index++, result, iterator.current);
  }
  return result;
}
```


