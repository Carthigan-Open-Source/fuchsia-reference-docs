
# singleWhereIndexedOrNull method

    *<Null safety>*


T? singleWhereIndexedOrNull
(bool test(int index, T element))


<p>The single element satisfying <code>test</code>.</p>
<p>Returns <code>null</code> if there are either none
or more than one element and index satisfying <code>test</code>.</p>

## Implementation

```dart
T? singleWhereIndexedOrNull(bool Function(int index, T element) test) {
  T? result;
  var found = false;
  var index = 0;
  for (var element in this) {
    if (test(index++, element)) {
      if (!found) {
        result = element;
        found = true;
      } else {
        return null;
      }
    }
  }
  return result;
}
```


