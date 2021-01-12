
# splitBetweenIndexed method

    *<Null safety>*


Iterable&lt;List&lt;T>> splitBetweenIndexed
(bool test(int index, T first, T second))


<p>Splits the elements into chunks between some elements and indices.</p>
<p>Each pair of adjacent elements and the index of the latter are
checked using <code>test</code> for whether a chunk should end between them.
If so, the elements since the previous chunk-splitting elements
are emitted as a list.
Any final elements are emitted at the end.</p>
<p>Example:</p>
<pre class="language-dart"><code class="language-dart">var parts = [1, 0, 2, 1, 5, 7, 6, 8, 9]
   .splitBetweenIndexed((i, v1, v2) =&gt; v1 &gt; v2);
print(parts); // ([1], [0, 2], [1, 5, 7], [6, 8, 9])
</code></pre>

## Implementation

```dart
Iterable<List<T>> splitBetweenIndexed(
    bool Function(int index, T first, T second) test) sync* {
  var iterator = this.iterator;
  if (!iterator.moveNext()) return;
  var previous = iterator.current;
  var chunk = <T>[previous];
  var index = 1;
  while (iterator.moveNext()) {
    var element = iterator.current;
    if (test(index++, previous, element)) {
      yield chunk;
      chunk = [];
    }
    chunk.add(element);
    previous = element;
  }
  yield chunk;
}
```


