
# warning method



void warning
(dynamic message, [[Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) error, [StackTrace](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/StackTrace-class.html) stackTrace])


<p>Log message at level <a href="../../package-logging_logging/Level/WARNING-constant.md">Level.WARNING</a>.</p>

## Implementation

```dart
void warning(message, [Object error, StackTrace stackTrace]) =>
    log(Level.WARNING, message, error, stackTrace);
```


