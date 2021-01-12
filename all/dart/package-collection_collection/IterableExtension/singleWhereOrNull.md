
# singleWhereOrNull method

    *<Null safety>*


T? singleWhereOrNull
(bool test(T element))


<p>The single element satisfying <code>test</code>.</p>
<p>Returns <code>null</code> if there are either no elements
or more than one element satisfying <code>test</code>.</p>
<p><strong>Notice</strong>: This behavior differs from <code>Iterable.singleWhere</code>
which always throws if there are more than one match,
and only calls the <code>orElse</code> function on zero matchs.</p>

## Implementation

```dart
T? singleWhereOrNull(bool Function(T element) test) {
  T? result;
  var found = false;
  for (var element in this) {
    if (test(element)) {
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


