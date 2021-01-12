
# lastWhereIndexedOrNull method

    *<Null safety>*


T? lastWhereIndexedOrNull
(bool test(int index, T element))


<p>The last element whose index and value satisfies <code>test</code>.</p>
<p>Returns <code>null</code> if no element and index satisfies <code>test</code>.</p>

## Implementation

```dart
T? lastWhereIndexedOrNull(bool Function(int index, T element) test) {
  T? result;
  var index = 0;
  for (var element in this) {
    if (test(index++, element)) result = element;
  }
  return result;
}
```


