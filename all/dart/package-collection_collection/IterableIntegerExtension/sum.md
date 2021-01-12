
# sum property

    *<Null safety>*


int sum
  


<p>The sum of the elements.</p>
<p>The sum is zero if the iterable is empty.</p>

## Implementation

```dart
int get sum {
  var result = 0;
  for (var value in this) {
    result += value;
  }
  return result;
}
```


