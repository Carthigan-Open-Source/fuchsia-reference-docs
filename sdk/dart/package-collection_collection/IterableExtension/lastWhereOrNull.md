
# lastWhereOrNull method

    *<Null safety>*


T? lastWhereOrNull
(bool test(T element))


<p>The last element satisfying <code>test</code>, or <code>null</code> if there are none.</p>

## Implementation

```dart
T? lastWhereOrNull(bool Function(T element) test) {
  T? result;
  for (var element in this) {
    if (test(element)) result = element;
  }
  return result;
}
```


