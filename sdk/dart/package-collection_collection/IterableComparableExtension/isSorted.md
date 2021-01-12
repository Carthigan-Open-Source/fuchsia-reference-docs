
# isSorted method

    *<Null safety>*


bool isSorted
([Comparator&lt;T>? compare])


<p>Whether the elements are sorted by the <code>compare</code> ordering.</p>
<p>If <code>compare</code> is omitted, it defaults to comparing the
elements using their natural <code>Comparable</code> ordering.</p>

## Implementation

```dart
bool isSorted([Comparator<T>? compare]) {
  if (compare != null) {
    return IterableExtension(this).isSorted(compare);
  }
  var iterator = this.iterator;
  if (!iterator.moveNext()) return true;
  var previousElement = iterator.current;
  while (iterator.moveNext()) {
    var element = iterator.current;
    if (previousElement.compareTo(element) > 0) return false;
    previousElement = element;
  }
  return true;
}
```


