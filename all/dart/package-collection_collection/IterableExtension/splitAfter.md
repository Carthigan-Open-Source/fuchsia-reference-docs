
# splitAfter method

    *<Null safety>*


Iterable&lt;List&lt;T>> splitAfter
(bool test(T element))


<p>Splits the elements into chunks before some elements.</p>
<p>Each element is checked using <code>test</code> for whether it should start a new chunk.
If so, the elements since the previous chunk-starting element
are emitted as a list.
Any final elements are emitted at the end.</p>
<p>Example:</p>
<pre class="language-dart"><code class="language-dart">var parts = [1, 0, 2, 1, 5, 7, 6, 8, 9].splitAfter(isPrime);
print(parts); // ([1, 0, 2], [1, 5], [7], [6, 8, 9])
</code></pre>

## Implementation

```dart
Iterable<List<T>> splitAfter(bool Function(T element) test) =>
    splitAfterIndexed((_, element) => test(element));
```


