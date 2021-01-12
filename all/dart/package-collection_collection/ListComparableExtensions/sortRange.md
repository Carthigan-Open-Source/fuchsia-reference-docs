
# sortRange method

    *<Null safety>*


void sortRange
(int start, int end, [int compare(E a, E b)])


<p>Sort a range of elements by <code>compare</code>.</p>
<p>If <code>compare</code> is omitted, the range is sorted according to the
natural ordering of the elements.</p>

## Implementation

```dart
void sortRange(int start, int end, [int Function(E a, E b)? compare]) {
  RangeError.checkValidRange(start, end, length);
  algorithms.quickSortBy<E, E>(
      this, identity, compare ?? compareComparable, start, end);
}
```


