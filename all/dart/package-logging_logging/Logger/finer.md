
# finer method



void finer
(dynamic message, [[Object](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/Object-class.html) error, [StackTrace](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/StackTrace-class.html) stackTrace])


<p>Log message at level <a href="../../package-logging_logging/Level/FINER-constant.md">Level.FINER</a>.</p>

## Implementation

```dart
void finer(message, [Object error, StackTrace stackTrace]) =&gt;
    log(Level.FINER, message, error, stackTrace);
```


