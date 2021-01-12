
# mergeSort&lt;E> function

    *<Null safety>*


void mergeSort
&lt;E>(List&lt;E> elements, {int start: 0, int? end, int compare(E, E)})

<p>Sorts a list between <code>start</code> (inclusive) and <code>end</code> (exclusive) using the
merge sort algorithm.</p>
<p>If <code>compare</code> is omitted, this defaults to calling <code>Comparable.compareTo</code> on
the objects. If any object is not <code>Comparable</code>, that throws a <code>TypeError</code>.</p>
<p>Merge-sorting works by splitting the job into two parts, sorting each
recursively, and then merging the two sorted parts.</p>
<p>This takes on the order of <code>n * log(n)</code> comparisons and moves to sort
<code>n</code> elements, but requires extra space of about the same size as the list
being sorted.</p>
<p>This merge sort is stable: Equal elements end up in the same order
as they started in.</p>

## Implementation

```dart
void mergeSort<E>(List<E> elements,
    {int start = 0, int? end, int Function(E, E)? compare}) {
  end = RangeError.checkValidRange(start, end, elements.length);
  compare ??= defaultCompare;

  var length = end - start;
  if (length < 2) return;
  if (length < _mergeSortLimit) {
    insertionSort(elements, compare: compare, start: start, end: end);
    return;
  }
  // Special case the first split instead of directly calling
  // _mergeSort, because the _mergeSort requires its target to
  // be different from its source, and it requires extra space
  // of the same size as the list to sort.
  // This split allows us to have only half as much extra space,
  // and allows the sorted elements to end up in the original list.
  var firstLength = (end - start) >> 1;
  var middle = start + firstLength;
  var secondLength = end - middle;
  // secondLength is always the same as firstLength, or one greater.
  var scratchSpace = List<E>.filled(secondLength, elements[start]);
  // TODO(linter/2097): Remove ignore when no longer required by linter.
  // See: https://github.com/dart-lang/linter/issues/2097
  E Function(E) id = identity; // ignore: omit_local_variable_types
  _mergeSort(elements, id, compare, middle, end, scratchSpace, 0);
  var firstTarget = end - firstLength;
  _mergeSort(elements, id, compare, start, middle, elements, firstTarget);
  _merge(id, compare, elements, firstTarget, end, scratchSpace, 0, secondLength,
      elements, start);
}
```


