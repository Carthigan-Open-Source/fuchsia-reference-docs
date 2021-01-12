
# insertionSort&lt;E> function

    *<Null safety>*


void insertionSort
&lt;E>(List&lt;E> elements, {int compare(E, E), int start: 0, int? end})

<p>Sort a list between <code>start</code> (inclusive) and <code>end</code> (exclusive) using
insertion sort.</p>
<p>If <code>compare</code> is omitted, this defaults to calling <code>Comparable.compareTo</code> on
the objects. In this case, the objects must be <code>Comparable</code>.</p>
<p>Insertion sort is a simple sorting algorithm. For <code>n</code> elements it does on
the order of <code>n * log(n)</code> comparisons but up to <code>n</code> squared moves. The
sorting is performed in-place, without using extra memory.</p>
<p>For short lists the many moves have less impact than the simple algorithm,
and it is often the favored sorting algorithm for short lists.</p>
<p>This insertion sort is stable: Equal elements end up in the same order
as they started in.</p>

## Implementation

```dart
void insertionSort<E>(List<E> elements,
    {int Function(E, E)? compare, int start = 0, int? end}) {
  // If the same method could have both positional and named optional
  // parameters, this should be (list, [start, end], {compare}).
  compare ??= defaultCompare;
  end ??= elements.length;

  for (var pos = start + 1; pos < end; pos++) {
    var min = start;
    var max = pos;
    var element = elements[pos];
    while (min < max) {
      var mid = min + ((max - min) >> 1);
      var comparison = compare(element, elements[mid]);
      if (comparison < 0) {
        max = mid;
      } else {
        min = mid + 1;
      }
    }
    elements.setRange(min + 1, pos + 1, elements, min);
    elements[min] = element;
  }
}
```


