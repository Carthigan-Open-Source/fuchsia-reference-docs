
# ComposedPseudoDir constructor




ComposedPseudoDir({@required dynamic directory, [List](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/List-class.html)&lt;[String](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/String-class.html)> inheritedNodes: const []})

<p>Constructs the <a href="../../package-fuchsia_vfs_vfs/ComposedPseudoDir-class.md">ComposedPseudoDir</a> and provides a list
of <code>inheritedServices</code> to proxy to the <code>directory</code>.</p>

## Implementation

```dart
ComposedPseudoDir({
  @required fidl_io.Directory directory,
  List&lt;String&gt; inheritedNodes = const [],
})  : assert(inheritedNodes != null),
      assert(directory != null),
      _inheritedNodes = List.of(inheritedNodes),
      _directory = directory;
```


