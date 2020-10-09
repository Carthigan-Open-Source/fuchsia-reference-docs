
# severe method



void severe
(dynamic message, [[Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) error, [StackTrace](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/StackTrace-class.html) stackTrace])


<p>Log message at level <a href="../../package-logging_logging/Level/SEVERE-constant.md">Level.SEVERE</a>.</p>

## Implementation

```dart
void severe(message, [Object error, StackTrace stackTrace]) =>
    log(Level.SEVERE, message, error, stackTrace);
```


