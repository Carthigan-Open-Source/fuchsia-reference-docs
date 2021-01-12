
# getRange method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L391)
    *<Null safety>*


Iterable&lt;E> getRange
(int start, int end)
_inherited_

<p>Returns an <code>Iterable</code> that iterates over the objects in the range
<code>start</code> inclusive to <code>end</code> exclusive.</p>
<p>The provided range, given by <code>start</code> and <code>end</code>, must be valid at the time
of the call.</p>
<p>A range from <code>start</code> to <code>end</code> is valid if <code>0 &lt;= start &lt;= end &lt;= len</code>, where
<code>len</code> is this list's <code>length</code>. The range starts at <code>start</code> and has length
<code>end - start</code>. An empty range (with <code>end == start</code>) is valid.</p>
<p>The returned <code>Iterable</code> behaves like <code>skip(start).take(end - start)</code>.
That is, it does <em>not</em> throw if this list changes size.</p>
<pre class="language-dart"><code>List&lt;String&gt; colors = ['red', 'green', 'blue', 'orange', 'pink'];
Iterable&lt;String&gt; range = colors.getRange(1, 4);
range.join(', ');  // 'green, blue, orange'
colors.length = 3;
range.join(', ');  // 'green, blue'
</code></pre>

## Implementation

```dart
Iterable<E> getRange(int start, int end) {
  RangeError.checkValidRange(start, end, this.length);
  return SubListIterable<E>(this, start, end);
}
```


