
# severe method

    *<Null safety>*


void severe
(dynamic message, [Object error, StackTrace stackTrace])


<p>Log message at level <a href="../../package-fuchsia_logger_logger/Level/SEVERE-constant.md">Level.SEVERE</a>.</p>

## Implementation

```dart
void severe(message, [Object error, StackTrace stackTrace]) =>
    log(Level.SEVERE, message, error, stackTrace);
```


