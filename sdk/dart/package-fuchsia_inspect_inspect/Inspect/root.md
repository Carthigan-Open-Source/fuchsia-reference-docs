


# root property




    *[<Null safety>](https://dart.dev/null-safety)*




[Node](../../package-fuchsia_inspect_inspect/Node-class.md)? root
  




<p>The root <a href="../../package-fuchsia_inspect_inspect/Node-class.md">Node</a> of this Inspect tree.</p>
<p>This node can't be deleted; trying to delete it is a NOP.</p>



## Implementation

```dart
Node? get root => _singleton!.root;
```








