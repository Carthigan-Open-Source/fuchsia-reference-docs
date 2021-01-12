
# lastOrNull property

    *<Null safety>*


T? lastOrNull
  


<p>The last element, or <code>null</code> if the iterable is empty.</p>

## Implementation

```dart
T? get lastOrNull {
  if (isEmpty) return null;
  return last;
}
```


