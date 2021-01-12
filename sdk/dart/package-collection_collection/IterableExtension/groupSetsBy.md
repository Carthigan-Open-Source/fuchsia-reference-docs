
# groupSetsBy&lt;K> method

    *<Null safety>*


Map&lt;K, Set&lt;T>> groupSetsBy
&lt;K>(K keyOf(T element))


<p>Groups elements into sets by <code>keyOf</code>.</p>

## Implementation

```dart
Map<K, Set<T>> groupSetsBy<K>(K Function(T element) keyOf) {
  var result = <K, Set<T>>{};
  for (var element in this) {
    (result[keyOf(element)] ??= <T>{})..add(element);
  }
  return result;
}
```


