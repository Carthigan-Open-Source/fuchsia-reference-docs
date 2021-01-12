
# lastIndexWhere method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L513)
    *<Null safety>*


int lastIndexWhere
(bool test(E element), [int? start])
_inherited_

<p>Returns the last index in the list that satisfies the provided <code>test</code>.</p>
<p>Searches the list from index <code>start</code> to 0.
The first time an object <code>o</code> is encountered so that <code>test(o)</code> is true,
the index of <code>o</code> is returned.
If <code>start</code> is omitted, it defaults to the <a href="../../package-collection_collection/UnmodifiableListView/length.md">length</a> of the list.</p>
<pre class="language-dart"><code>List&lt;String&gt; notes = ['do', 're', 'mi', 're'];
notes.lastIndexWhere((note) =&gt; note.startsWith('r'));       // 3
notes.lastIndexWhere((note) =&gt; note.startsWith('r'), 2);    // 1
</code></pre>
<p>Returns -1 if <code>element</code> is not found.</p>
<pre class="language-dart"><code>notes.lastIndexWhere((note) =&gt; note.startsWith('k'));    // -1
</code></pre>

## Implementation

```dart
int lastIndexWhere(bool test(E element), [int? start]) {
  if (start == null || start >= this.length) start = this.length - 1;

  // TODO(38493): The previous line should promote.
  if (start == null) throw "!";

  for (int i = start; i >= 0; i--) {
    if (test(this[i])) return i;
  }
  return -1;
}
```


