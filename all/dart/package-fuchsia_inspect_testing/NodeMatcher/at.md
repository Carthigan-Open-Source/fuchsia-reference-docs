
# at method



[NodeMatcher](../../package-fuchsia_inspect_testing/NodeMatcher-class.md) at
([List](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/List-class.html)&lt;[String](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/String-class.html)> path)


<p>Get a NodeMatcher for the node at the given path below this one.</p>
<p>If any step of the path could not be found or is not a node,
an error is recorded and an invalid NodeMatcher is returned.</p>

## Implementation

```dart
NodeMatcher at(List&lt;String&gt; path) {
  if (!_valid) {
    &#47;&#47; No error, it was already recorded by the creation of this.
    return NodeMatcher._invalid(_parent);
  }

  int curIndex = _index;
  for (var p in path) {
    int next = _parent._findNamedValue(p, curIndex);
    if (next == 0) {
      _parent._addError(&#39;Cannot find node $p in $path&#39;);
      return NodeMatcher._invalid(_parent);
    } else if (Block.read(_parent._holder, next).type !=
        BlockType.nodeValue) {
      _parent._addError(&#39;Value $p in $path found, but it is not a node&#39;);
      return NodeMatcher._invalid(_parent);
    }

    curIndex = next;
  }
  return NodeMatcher._valid(_parent, curIndex);
}
```


