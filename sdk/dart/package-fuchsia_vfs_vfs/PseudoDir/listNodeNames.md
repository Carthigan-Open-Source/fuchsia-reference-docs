
# listNodeNames method



[List](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/List-class.html)&lt;[String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)> listNodeNames
()


<p>Returns names of the the nodes present in this directory.</p>

## Implementation

```dart
List<String> listNodeNames() {
  return _treeEntries.map((f) => f.name).toList();
}
```


