
# firstWhereIndexedOrNull method

    *<Null safety>*


T? firstWhereIndexedOrNull
(bool test(int index, T element))


<p>The first element whose value and index satisfies <code>test</code>.</p>
<p>Returns <code>null</code> if there are no element and index satisfying <code>test</code>.</p>

## Implementation

```dart
T? firstWhereIndexedOrNull(bool Function(int index, T element) test) {
  var index = 0;
  for (var element in this) {
    if (test(index++, element)) return element;
  }
  return null;
}
```


