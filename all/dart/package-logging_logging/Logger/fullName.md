
# fullName property



[String](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/String-class.html) fullName
  


<p>The full name of this logger, which includes the parent's full name.</p>

## Implementation

```dart
String get fullName =>
    (parent == null || parent.name == '') ? name : '${parent.fullName}.$name';
```


