
# splitBetween method

    *<Null safety>*


Iterable&lt;List&lt;T>> splitBetween
(bool test(T first, T second))


<p>Splits the elements into chunks between some elements.</p>
<p>Each pair of adjacent elements are checked using <code>test</code>
for whether a chunk should end between them.
If so, the elements since the previous chunk-splitting elements
are emitted as a list.
Any final elements are emitted at the end.</p>
<p>Example:</p>
<pre class="language-dart"><code class="language-dart">var parts = [1, 0, 2, 1, 5, 7, 6, 8, 9].splitBetween((i, v1, v2) =&gt; v1 &gt; v2);
print(parts); // ([1], [0, 2], [1, 5, 7], [6, 8, 9])
</code></pre>

## Implementation

```dart
Iterable<List<T>> splitBetween(bool Function(T first, T second) test) =>
    splitBetweenIndexed((_, first, second) => test(first, second));
```


