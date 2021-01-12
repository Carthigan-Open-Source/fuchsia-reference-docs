
# indexWhere method

    *<Null safety>*

- @override

int indexWhere
(bool test(E), [int start = 0])
_override_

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
@override
int indexWhere(bool Function(E) test, [int start = 0]) =>
    _base.indexWhere(test, start);
```


