
# singleOrNull property

    *<Null safety>*


T? singleOrNull
  


<p>The single element of the iterable, or <code>null</code>.</p>
<p>The value is <code>null</code> if the iterable is empty
or it contains more than one element.</p>

## Implementation

```dart
T? get singleOrNull {
  var iterator = this.iterator;
  if (iterator.moveNext()) {
    var result = iterator.current;
    if (!iterator.moveNext()) {
      return result;
    }
  }
  return null;
}
```


