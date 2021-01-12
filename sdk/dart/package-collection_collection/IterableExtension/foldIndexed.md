
# foldIndexed&lt;R> method

    *<Null safety>*


R foldIndexed
&lt;R>(R initialValue, R combine(int index, R previous, T element))


<p>Combine the elements with a value and the current index.</p>
<p>Calls <code>combine</code> for each element with the current index,
the result of the previous call, or <code>initialValue</code> for the first element,
and the current element.</p>
<p>Returns the result of the last call to <code>combine</code>,
or <code>initialValue</code> if there are no elements.</p>

## Implementation

```dart
R foldIndexed<R>(
    R initialValue, R Function(int index, R previous, T element) combine) {
  var result = initialValue;
  var index = 0;
  for (var element in this) {
    result = combine(index++, result, element);
  }
  return result;
}
```


