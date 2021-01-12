
# sublist method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L382)
    *<Null safety>*


List&lt;E> sublist
(int start, [int? end])
_inherited_

<p>Returns a new list containing the elements between <code>start</code> and <code>end</code>.</p>
<p>The new list is a <code>List&lt;E&gt;</code> containing the elements of this list at
positions greater than or equal to <code>start</code> and less than <code>end</code> in the same
order as they occur in this list.</p>
<pre class="language-dart"><code class="language-dart">var colors = ["red", "green", "blue", "orange", "pink"];
print(colors.sublist(1, 3)); // [green, blue]
</code></pre>
<p>If <code>end</code> is omitted, it defaults to the <a href="../../package-collection_collection/UnmodifiableListView/length.md">length</a> of this list.</p>
<pre class="language-dart"><code class="language-dart">print(colors.sublist(1)); // [green, blue, orange, pink]
</code></pre>
<p>The <code>start</code> and <code>end</code> positions must satisfy the relations
0 ≤ <code>start</code> ≤ <code>end</code> ≤ <code>this.length</code>
If <code>end</code> is equal to <code>start</code>, then the returned list is empty.</p>

## Implementation

```dart
List<E> sublist(int start, [int? end]) {
  int listLength = this.length;
  end ??= listLength;
  if (end == null) throw "!"; // TODO(38493): The `??=` should promote.

  RangeError.checkValidRange(start, end, listLength);
  return List.from(getRange(start, end));
}
```


