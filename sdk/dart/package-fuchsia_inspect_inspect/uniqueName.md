
# uniqueName function



[String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) uniqueName
([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) prefix)

<p>Utility function to Generate unique names for nodes and properties.</p>

## Implementation

```dart
String uniqueName(String prefix) {
  final suffix = _nextSuffix++;
  return '$prefix$suffix';
}
```


