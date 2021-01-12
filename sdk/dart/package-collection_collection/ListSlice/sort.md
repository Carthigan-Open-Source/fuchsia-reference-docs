
# sort method

    *<Null safety>*

- @override

void sort
([int compare(E a, E b)])
_override_

<p>Sorts this list according to the order specified by the <code>compare</code> function.</p>
<p>The <code>compare</code> function must act as a <code>Comparator</code>.</p>
<pre class="language-dart"><code>List&lt;String&gt; numbers = ['two', 'three', 'four'];
// Sort from shortest to longest.
numbers.sort((a, b) =&gt; a.length.compareTo(b.length));
print(numbers);  // [two, four, three]
</code></pre>
<p>The default List implementations use <code>Comparable.compare</code> if
<code>compare</code> is omitted.</p>
<pre class="language-dart"><code>List&lt;int&gt; nums = [13, 2, -11];
nums.sort();
print(nums);  // [-11, 2, 13]
</code></pre>
<p>A <code>Comparator</code> may compare objects as equal (return zero), even if they
are distinct objects.
The sort function is not guaranteed to be stable, so distinct objects
that compare as equal may occur in any order in the result:</p>
<pre class="language-dart"><code>List&lt;String&gt; numbers = ['one', 'two', 'three', 'four'];
numbers.sort((a, b) =&gt; a.length.compareTo(b.length));
print(numbers);  // [one, two, four, three] OR [two, one, four, three]
</code></pre>

## Implementation

```dart
@override
void sort([int Function(E a, E b)? compare]) {
  if (source.length != _initialSize) {
    throw ConcurrentModificationError(source);
  }
  compare ??= defaultCompare;
  quickSort(source, compare, start, start + length);
}
```


