
# maxOrNull property

    *<Null safety>*


T? maxOrNull
  


<p>A maximal element of the iterable, or <code>null</code> if the iterable is empty.</p>

## Implementation

```dart
T? get maxOrNull {
  var iterator = this.iterator;
  if (iterator.moveNext()) {
    var value = iterator.current;
    while (iterator.moveNext()) {
      var newValue = iterator.current;
      if (value.compareTo(newValue) < 0) {
        value = newValue;
      }
    }
    return value;
  }
  return null;
}
```


