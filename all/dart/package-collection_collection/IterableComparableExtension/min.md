
# min property

    *<Null safety>*


T min
  


<p>A minimal element of the iterable.</p>
<p>The iterable must not be empty.</p>

## Implementation

```dart
T get min {
  var iterator = this.iterator;
  if (iterator.moveNext()) {
    var value = iterator.current;
    while (iterator.moveNext()) {
      var newValue = iterator.current;
      if (value.compareTo(newValue) > 0) {
        value = newValue;
      }
    }
    return value;
  }
  throw StateError('No element');
}
```


