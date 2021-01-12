
# firstWhereOrNull method

    *<Null safety>*


T? firstWhereOrNull
(bool test(T element))


<p>The first element satisfying <code>test</code>, or <code>null</code> if there are none.</p>

## Implementation

```dart
T? firstWhereOrNull(bool Function(T element) test) {
  for (var element in this) {
    if (test(element)) return element;
  }
  return null;
}
```


