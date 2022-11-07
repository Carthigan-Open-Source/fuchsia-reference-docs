


# ComposedPseudoDir constructor




    *[<Null safety>](https://dart.dev/null-safety)*



ComposedPseudoDir({required dynamic directory, List&lt;String> inheritedNodes = const []})


<p>Constructs the <a href="../../package-fuchsia_vfs_vfs/ComposedPseudoDir-class.md">ComposedPseudoDir</a> and provides a list
of <code>inheritedServices</code> to proxy to the <code>directory</code>.</p>



## Implementation

```dart
ComposedPseudoDir({
  required fidl_io.Directory directory,
  List<String> inheritedNodes = const [],
})  : assert(inheritedNodes != null),
      assert(directory != null),
      _inheritedNodes = List.of(inheritedNodes),
      _directory = directory;
```







