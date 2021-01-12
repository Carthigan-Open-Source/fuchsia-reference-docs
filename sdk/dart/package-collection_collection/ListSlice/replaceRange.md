
# replaceRange method

    *<Null safety>*

- @override

void replaceRange
(int start, int end, Iterable&lt;E> newContents)
_override_

<p>Removes the objects in the range <code>start</code> inclusive to <code>end</code> exclusive
and inserts the contents of <code>replacement</code> in its place.</p>
<pre class="language-dart"><code>List&lt;int&gt; list = [1, 2, 3, 4, 5];
list.replaceRange(1, 4, [6, 7]);
list.join(', '); // '1, 6, 7, 5'
</code></pre>
<p>The provided range, given by <code>start</code> and <code>end</code>, must be valid.
A range from <code>start</code> to <code>end</code> is valid if <code>0 &lt;= start &lt;= end &lt;= len</code>, where
<code>len</code> is this list's <code>length</code>. The range starts at <code>start</code> and has length
<code>end - start</code>. An empty range (with <code>end == start</code>) is valid.</p>
<p>This method does not work on fixed-length lists, even when <code>replacement</code>
has the same number of elements as the replaced range. In that case use
<a href="../../package-collection_collection/ListSlice/setRange.md">setRange</a> instead.</p>

## Implementation

```dart
@override
void replaceRange(int start, int end, Iterable<E> newContents) {
  throw UnsupportedError('Cannot remove from a fixed-length list');
}
```


