
# config method

    *<Null safety>*


void config
(dynamic message, [Object error, StackTrace stackTrace])


<p>Log message at level <a href="../../package-fuchsia_logger_logger/Level/CONFIG-constant.md">Level.CONFIG</a>.</p>

## Implementation

```dart
void config(message, [Object error, StackTrace stackTrace]) =>
    log(Level.CONFIG, message, error, stackTrace);
```


