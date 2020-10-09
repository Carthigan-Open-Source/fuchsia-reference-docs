
# child method



[Node](../../package-fuchsia_inspect_inspect/Node-class.md) child
([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name)


<p>Returns a child <a href="../../package-fuchsia_inspect_inspect/Node-class.md">Node</a> with <code>name</code>.</p>
<p>If a child with <code>name</code> already exists and was not deleted, this
method returns it. Otherwise, it creates a new <a href="../../package-fuchsia_inspect_inspect/Node-class.md">Node</a>.</p>

## Implementation

```dart
Node child(String name) {
  if (_writer == null) {
    return Node.deleted();
  }
  if (_children.containsKey(name)) {
    return _children[name];
  }
  return _children[name] = Node._(this, name, index, _writer);
}
```


