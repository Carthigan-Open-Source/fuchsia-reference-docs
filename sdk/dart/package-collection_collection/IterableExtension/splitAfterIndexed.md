
# splitAfterIndexed method

    *<Null safety>*


Iterable&lt;List&lt;T>> splitAfterIndexed
(bool test(int index, T element))


<p>Splits the elements into chunks after some elements and indices.</p>
<p>Each element and index is checked using <code>test</code>
for whether it should end the current chunk.
If so, the elements since the previous chunk-ending element
are emitted as a list.
Any final elements are emitted at the end, whether the last
element should be split after or not.</p>
<p>Example:</p>
<pre class="language-dart"><code class="language-dart">var parts = [1, 0, 2, 1, 5, 7, 6, 8, 9].splitAfterIndexed((i, v) =&gt; i &lt; v);
print(parts); // ([1, 0], [2, 1], [5, 7, 6], [8, 9])
</code></pre>

## Implementation

```dart
Iterable<List<T>> splitAfterIndexed(
    bool Function(int index, T element) test) sync* {
  var index = 0;
  List<T>? chunk;
  for (var element in this) {
    (chunk ??= []).add(element);
    if (test(index++, element)) {
      yield chunk;
      chunk = null;
    }
  }
  if (chunk != null) yield chunk;
}
```


