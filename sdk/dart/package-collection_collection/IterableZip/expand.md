
# expand&lt;T> method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/iterable.dart#L252)
    *<Null safety>*


Iterable&lt;T> expand
&lt;T>(Iterable&lt;T> f(List&lt;T> element))
_inherited_

<p>Expands each element of this <code>Iterable</code> into zero or more elements.</p>
<p>The resulting Iterable runs through the elements returned
by <code>f</code> for each element of this, in iteration order.</p>
<p>The returned <code>Iterable</code> is lazy, and calls <code>f</code> for each element
of this every time it's iterated.</p>
<p>Example:</p>
<pre class="language-dart"><code>var pairs = [[1, 2], [3, 4]];
var flattened = pairs.expand((pair) =&gt; pair).toList();
print(flattened); // =&gt; [1, 2, 3, 4];

var input = [1, 2, 3];
var duplicated = input.expand((i) =&gt; [i, i]).toList();
print(duplicated); // =&gt; [1, 1, 2, 2, 3, 3]
</code></pre>

## Implementation

```dart
Iterable<T> expand<T>(Iterable<T> f(E element)) =>
    ExpandIterable<E, T>(this, f);
```


