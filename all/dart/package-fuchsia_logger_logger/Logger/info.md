
# info method

    *<Null safety>*


void info
(dynamic message, [Object error, StackTrace stackTrace])


<p>Log message at level <a href="../../package-fuchsia_logger_logger/Level/INFO-constant.md">Level.INFO</a>.</p>

## Implementation

```dart
void info(message, [Object error, StackTrace stackTrace]) =>
    log(Level.INFO, message, error, stackTrace);
```


