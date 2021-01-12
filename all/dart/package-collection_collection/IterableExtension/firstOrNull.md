
# firstOrNull property

    *<Null safety>*


T? firstOrNull
  


<p>The first element, or <code>null</code> if the iterable is empty.</p>

## Implementation

```dart
T? get firstOrNull {
  var iterator = this.iterator;
  if (iterator.moveNext()) return iterator.current;
  return null;
}
```


