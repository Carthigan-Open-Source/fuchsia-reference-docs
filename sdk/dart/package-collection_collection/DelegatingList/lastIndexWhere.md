
# lastIndexWhere method

    *<Null safety>*

- @override

int lastIndexWhere
(bool test(E), [int? start])
_override_

<p>Returns the last index in the list that satisfies the provided <code>test</code>.</p>
<p>Searches the list from index <code>start</code> to 0.
The first time an object <code>o</code> is encountered so that <code>test(o)</code> is true,
the index of <code>o</code> is returned.
If <code>start</code> is omitted, it defaults to the <a href="../../package-collection_collection/DelegatingList/length.md">length</a> of the list.</p>
<pre class="language-dart"><code>List&lt;String&gt; notes = ['do', 're', 'mi', 're'];
notes.lastIndexWhere((note) =&gt; note.startsWith('r'));       // 3
notes.lastIndexWhere((note) =&gt; note.startsWith('r'), 2);    // 1
</code></pre>
<p>Returns -1 if <code>element</code> is not found.</p>
<pre class="language-dart"><code>notes.lastIndexWhere((note) =&gt; note.startsWith('k'));    // -1
</code></pre>

## Implementation

```dart
@override
int lastIndexWhere(bool Function(E) test, [int? start]) =>
    _base.lastIndexWhere(test, start);
```


