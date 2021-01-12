
# fillRange method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L403)
    *<Null safety>*


void fillRange
(int start, int end, [E? fill])
_inherited_

<p>Sets the objects in the range <code>start</code> inclusive to <code>end</code> exclusive
to the given <code>fillValue</code>.</p>
<p>The provided range, given by <code>start</code> and <code>end</code>, must be valid.
A range from <code>start</code> to <code>end</code> is valid if <code>0 &lt;= start &lt;= end &lt;= len</code>, where
<code>len</code> is this list's <code>length</code>. The range starts at <code>start</code> and has length
<code>end - start</code>. An empty range (with <code>end == start</code>) is valid.</p>
<p>Example:</p>
<pre class="language-dart"><code class="language-dart"> List&lt;int&gt; list = new List(3);
    list.fillRange(0, 2, 1);
    print(list); //  [1, 1, null]
</code></pre>
<p>If the element type is not nullable, omitting <code>fillValue</code> or passing <code>null</code>
as <code>fillValue</code> will make the <code>fillRange</code> fail.</p>

## Implementation

```dart
void fillRange(int start, int end, [E? fill]) {
  // Hoist the case to fail eagerly if the user provides an invalid `null`
  // value (or omits it) when E is a non-nullable type.
  E value = fill as E;
  RangeError.checkValidRange(start, end, this.length);
  for (int i = start; i < end; i++) {
    this[i] = value;
  }
}
```


