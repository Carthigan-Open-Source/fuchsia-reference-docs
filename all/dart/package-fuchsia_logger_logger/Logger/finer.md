
# finer method

    *<Null safety>*


void finer
(dynamic message, [Object error, StackTrace stackTrace])


<p>Log message at level <a href="../../package-fuchsia_logger_logger/Level/FINER-constant.md">Level.FINER</a>.</p>

## Implementation

```dart
void finer(message, [Object error, StackTrace stackTrace]) =>
    log(Level.FINER, message, error, stackTrace);
```


