
# groupBy&lt;S, T> function

    *<Null safety>*


Map&lt;T, List&lt;S>> groupBy
&lt;S, T>(Iterable&lt;S> values, T key(S))

<p>Groups the elements in <code>values</code> by the value returned by <code>key</code>.</p>
<p>Returns a map from keys computed by <code>key</code> to a list of all values for which
<code>key</code> returns that key. The values appear in the list in the same relative
order as in <code>values</code>.</p>

## Implementation

```dart
Map<T, List<S>> groupBy<S, T>(Iterable<S> values, T Function(S) key) {
  var map = <T, List<S>>{};
  for (var element in values) {
    (map[key(element)] ??= []).add(element);
  }
  return map;
}
```


