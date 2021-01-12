
# sortByCompare&lt;K> method

    *<Null safety>*


void sortByCompare
&lt;K>(K keyOf(E element), int compare(K a, K b), [int start = 0, int? end])


<p>Sorts elements by the <code>compare</code> of their <code>keyOf</code> property.</p>
<p>Sorts elements from <code>start</code> to <code>end</code>, defaulting to the entire list.</p>

## Implementation

```dart
void sortByCompare<K>(
    K Function(E element) keyOf, int Function(K a, K b) compare,
    [int start = 0, int? end]) {
  quickSortBy(this, keyOf, compare, start, end);
}
```


