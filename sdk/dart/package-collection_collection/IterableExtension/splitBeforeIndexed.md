
# splitBeforeIndexed method

    *<Null safety>*


Iterable&lt;List&lt;T>> splitBeforeIndexed
(bool test(int index, T element))


<p>Splits the elements into chunks before some elements and indices.</p>
<p>Each element and index except the first is checked using <code>test</code>
for whether it should start a new chunk.
If so, the elements since the previous chunk-starting element
are emitted as a list.
Any final elements are emitted at the end.</p>
<p>Example:</p>
<pre class="language-dart"><code class="language-dart">var parts = [1, 0, 2, 1, 5, 7, 6, 8, 9]
    .splitBeforeIndexed((i, v) =&gt; i &lt; v);
print(parts); // ([1], [0, 2], [1, 5, 7], [6, 8, 9])
</code></pre>

## Implementation

```dart
Iterable<List<T>> splitBeforeIndexed(
    bool Function(int index, T element) test) sync* {
  var iterator = this.iterator;
  if (!iterator.moveNext()) {
    return;
  }
  var index = 1;
  var chunk = [iterator.current];
  while (iterator.moveNext()) {
    var element = iterator.current;
    if (test(index++, element)) {
      yield chunk;
      chunk = [];
    }
    chunk.add(element);
  }
  yield chunk;
}
```


