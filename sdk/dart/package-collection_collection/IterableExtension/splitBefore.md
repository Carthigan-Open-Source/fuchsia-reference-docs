
# splitBefore method

    *<Null safety>*


Iterable&lt;List&lt;T>> splitBefore
(bool test(T element))


<p>Splits the elements into chunks before some elements.</p>
<p>Each element except the first is checked using <code>test</code>
for whether it should start a new chunk.
If so, the elements since the previous chunk-starting element
are emitted as a list.
Any final elements are emitted at the end.</p>
<p>Example:
Example:</p>
<pre class="language-dart"><code class="language-dart">var parts = [1, 2, 3, 4, 5, 6, 7, 8, 9].split(isPrime);
print(parts); // ([1], [2], [3, 4], [5, 6], [7, 8, 9])
</code></pre>

## Implementation

```dart
Iterable<List<T>> splitBefore(bool Function(T element) test) =>
    splitBeforeIndexed((_, element) => test(element));
```


