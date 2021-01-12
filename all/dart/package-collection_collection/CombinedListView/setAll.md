
# setAll method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L575)
    *<Null safety>*


void setAll
(int index, Iterable&lt;T> iterable)
_inherited_

<p>Overwrites objects of <code>this</code> with the objects of <code>iterable</code>, starting
at position <code>index</code> in this list.</p>
<pre class="language-dart"><code>List&lt;String&gt; list = ['a', 'b', 'c'];
list.setAll(1, ['bee', 'sea']);
list.join(', '); // 'a, bee, sea'
</code></pre>
<p>This operation does not increase the length of <code>this</code>.</p>
<p>The <code>index</code> must be non-negative and no greater than <a href="../../package-collection_collection/CombinedListView/length.md">length</a>.</p>
<p>The <code>iterable</code> must not have more elements than what can fit from <code>index</code>
to <a href="../../package-collection_collection/CombinedListView/length.md">length</a>.</p>
<p>If <code>iterable</code> is based on this list, its values may change /during/ the
<code>setAll</code> operation.</p>

## Implementation

```dart
void setAll(int index, Iterable<E> iterable) {
  if (iterable is List) {
    setRange(index, index + iterable.length, iterable);
  } else {
    for (E element in iterable) {
      this[index++] = element;
    }
  }
}
```


