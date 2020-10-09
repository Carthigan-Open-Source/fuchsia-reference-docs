
# bound property



[Future](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Future-class.html)&lt;[Null](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Null-class.html)> bound
  


<p>A future that completes when the proxy is bound.</p>

## Implementation

```dart
Future<Null> get bound => _boundCompleter.future;
```


