
# groupFoldBy&lt;K, G> method

    *<Null safety>*


Map&lt;K, G> groupFoldBy
&lt;K, G>(K keyOf(T element), G combine(G? previous, T element))


<p>Groups elements by <code>keyOf</code> then folds the elements in each group.</p>
<p>A key is found for each element using <code>keyOf</code>.
Then the elements with the same key are all folded using <code>combine</code>.
The first call to <code>combine</code> for a particular key receives <code>null</code> as
the previous value, the remaining ones receive the result of the previous call.</p>
<p>Can be used to <em>group</em> elements into arbitrary collections.
For example <code>groupSetsBy</code> could be written as:</p>
<pre class="language-dart"><code class="language-dart">iterable.groupFoldBy(keyOf,
    (Set&lt;T&gt;? previous, T element) =&gt; (previous ?? &lt;T&gt;{})..add(element));
</code></pre>

## Implementation

```dart
Map<K, G> groupFoldBy<K, G>(
    K Function(T element) keyOf, G Function(G? previous, T element) combine) {
  var result = <K, G>{};
  for (var element in this) {
    var key = keyOf(element);
    result[key] = combine(result[key], element);
  }
  return result;
}
```


