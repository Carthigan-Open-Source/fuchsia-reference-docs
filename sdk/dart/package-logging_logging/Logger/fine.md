
# fine method



void fine
(dynamic message, [[Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) error, [StackTrace](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/StackTrace-class.html) stackTrace])


<p>Log message at level <a href="../../package-logging_logging/Level/FINE-constant.md">Level.FINE</a>.</p>

## Implementation

```dart
void fine(message, [Object error, StackTrace stackTrace]) =>
    log(Level.FINE, message, error, stackTrace);
```


