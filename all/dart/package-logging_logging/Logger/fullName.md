
# fullName property



[String](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/String-class.html) fullName
  


<p>The full name of this logger, which includes the parent's full name.</p>

## Implementation

```dart
String get fullName =&gt;
    (parent == null || parent.name == &#39;&#39;) ? name : &#39;${parent.fullName}.$name&#39;;
```


