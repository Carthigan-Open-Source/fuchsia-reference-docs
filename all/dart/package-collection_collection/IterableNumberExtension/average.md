
# average property

    *<Null safety>*


double average
  


<p>The arithmetic mean of the elements of a non-empty iterable.</p>
<p>The arithmetic mean is the sum of the elements
divided by the number of elements.</p>
<p>The iterable must not be empty.</p>

## Implementation

```dart
double get average {
  var result = 0.0;
  var count = 0;
  for (var value in this) {
    count += 1;
    result += (value - result) / count;
  }
  if (count == 0) throw StateError('No elements');
  return result;
}
```


