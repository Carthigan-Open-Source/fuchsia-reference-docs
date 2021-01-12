
# sum property

    *<Null safety>*


double sum
  


<p>The sum of the elements.</p>
<p>The sum is zero if the iterable is empty.</p>

## Implementation

```dart
double get sum {
  var result = 0.0;
  for (var value in this) {
    result += value;
  }
  return result;
}
```


