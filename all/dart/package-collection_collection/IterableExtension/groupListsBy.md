
# groupListsBy&lt;K> method

    *<Null safety>*


Map&lt;K, List&lt;T>> groupListsBy
&lt;K>(K keyOf(T element))


<p>Groups elements into lists by <code>keyOf</code>.</p>

## Implementation

```dart
Map<K, List<T>> groupListsBy<K>(K Function(T element) keyOf) {
  var result = <K, List<T>>{};
  for (var element in this) {
    (result[keyOf(element)] ??= [])..add(element);
  }
  return result;
}
```


