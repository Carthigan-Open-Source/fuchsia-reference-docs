


# Node.deleted constructor




    *[<Null safety>](https://dart.dev/null-safety)*



Node.deleted()


<p>Creates a Node that never does anything.</p>
<p>These are returned when calling createChild on a deleted <a href="../../package-fuchsia_inspect_inspect/Node-class.md">Node</a>.</p>



## Implementation

```dart
Node.deleted()
    : _writer = null,
      _parent = null,
      _name = null,
      index = invalidIndex;
```







