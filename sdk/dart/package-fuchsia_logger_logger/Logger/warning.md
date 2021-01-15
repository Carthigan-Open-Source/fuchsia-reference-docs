
# warning method

    *<Null safety>*


void warning
(dynamic message, [Object error, StackTrace stackTrace])


<p>Log message at level <a href="../../package-fuchsia_logger_logger/Level/WARNING-constant.md">Level.WARNING</a>.</p>

## Implementation

```dart
void warning(message, [Object error, StackTrace stackTrace]) =>
    log(Level.WARNING, message, error, stackTrace);
```


