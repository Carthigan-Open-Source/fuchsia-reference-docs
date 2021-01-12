
# equals method

    *<Null safety>*

- @override

bool equals
(List&lt;E>? list1, List&lt;E>? list2)
_override_

<p>Compare two elements for being equal.</p>
<p>This should be a proper equality relation.</p>

## Implementation

```dart
@override
bool equals(List<E>? list1, List<E>? list2) {
  if (identical(list1, list2)) return true;
  if (list1 == null || list2 == null) return false;
  var length = list1.length;
  if (length != list2.length) return false;
  for (var i = 0; i < length; i++) {
    if (!_elementEquality.equals(list1[i], list2[i])) return false;
  }
  return true;
}
```


