
# binarySearch method

    *<Null safety>*


int binarySearch
(E element, [int compare(E, E)])


<p>Returns the index of <code>element</code> in this sorted list.</p>
<p>Uses binary search to find the location of <code>element</code>.
The list <em>must</em> be sorted according to <code>compare</code>,
otherwise the result is unspecified.
If <code>compare</code> is omitted, it uses the natural order of the elements.</p>
<p>Returns -1 if <code>element</code> does not occur in this list.</p>

## Implementation

```dart
int binarySearch(E element, [int Function(E, E)? compare]) =>
    algorithms.binarySearchBy<E, E>(
        this, identity, compare ?? compareComparable, element);
```


