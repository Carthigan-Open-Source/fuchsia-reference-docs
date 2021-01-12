
# sum property

    *<Null safety>*


num sum
  


<p>The sum of the elements.</p>
<p>The sum is zero if the iterable is empty.</p>

## Implementation

```dart
num get sum {
  num result = 0;
  for (var value in this) {
    result += value;
  }
  return result;
}
```


