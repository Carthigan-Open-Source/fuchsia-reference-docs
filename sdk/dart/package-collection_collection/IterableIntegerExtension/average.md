
# average property

    *<Null safety>*


double average
  


<p>The arithmetic mean of the elements of a non-empty iterable.</p>
<p>The arithmetic mean is the sum of the elements
divided by the number of elements.
This method is specialized for integers,
and may give a different result than <code>IterableNumberExtension.average</code>
for the same values, because the the number algorithm
converts all numbers to doubles.</p>
<p>The iterable must not be empty.</p>

## Implementation

```dart
double get average {
  var average = 0;
  var remainder = 0;
  var count = 0;
  for (var value in this) {
    // Invariant: Sum of values so far = average * count + remainder.
    // (Unless overflow has occurred).
    count += 1;
    var delta = value - average + remainder;
    average += delta ~/ count;
    remainder = delta.remainder(count);
  }
  if (count == 0) throw StateError('No elements');
  return average + remainder / count;
}
```


