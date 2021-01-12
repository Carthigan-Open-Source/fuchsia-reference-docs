
# indexWhere method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L493)
    *<Null safety>*


int indexWhere
(bool test(E element), [int start = 0])
_inherited_

<p>Returns the first index in the list that satisfies the provided <code>test</code>.</p>
<p>Searches the list from index <code>start</code> to the end of the list.
The first time an object <code>o</code> is encountered so that <code>test(o)</code> is true,
the index of <code>o</code> is returned.</p>
<pre class="language-dart"><code>List&lt;String&gt; notes = ['do', 're', 'mi', 're'];
notes.indexWhere((note) =&gt; note.startsWith('r'));       // 1
notes.indexWhere((note) =&gt; note.startsWith('r'), 2);    // 3
</code></pre>
<p>Returns -1 if <code>element</code> is not found.</p>
<pre class="language-dart"><code>notes.indexWhere((note) =&gt; note.startsWith('k'));    // -1
</code></pre>

## Implementation

```dart
int indexWhere(bool test(E element), [int start = 0]) {
  if (start < 0) start = 0;
  for (int i = start; i < this.length; i++) {
    if (test(this[i])) return i;
  }
  return -1;
}
```


