
# config method

    *<Null safety>*


void config
(dynamic message, [Object error, StackTrace stackTrace])


<p>Log message at level <a href="../../package-logging_logging/Level/CONFIG-constant.md">Level.CONFIG</a>.</p>

## Implementation

```dart
void config(message, [Object error, StackTrace stackTrace]) =>
    log(Level.CONFIG, message, error, stackTrace);
```


