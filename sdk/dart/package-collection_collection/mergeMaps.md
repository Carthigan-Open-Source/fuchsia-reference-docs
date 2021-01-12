
# mergeMaps&lt;K, V> function

    *<Null safety>*


Map&lt;K, V> mergeMaps
&lt;K, V>(Map&lt;K, V> map1, Map&lt;K, V> map2, {V value(V, V)})

<p>Returns a new map with all key/value pairs in both <code>map1</code> and <code>map2</code>.</p>
<p>If there are keys that occur in both maps, the <code>value</code> function is used to
select the value that goes into the resulting map based on the two original
values. If <code>value</code> is omitted, the value from <code>map2</code> is used.</p>

## Implementation

```dart
Map<K, V> mergeMaps<K, V>(Map<K, V> map1, Map<K, V> map2,
    {V Function(V, V)? value}) {
  var result = Map<K, V>.of(map1);
  if (value == null) return result..addAll(map2);

  map2.forEach((key, mapValue) {
    result[key] =
        result.containsKey(key) ? value(result[key] as V, mapValue) : mapValue;
  });
  return result;
}
```


