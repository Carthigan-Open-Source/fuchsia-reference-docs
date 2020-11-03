
# fine method

    *<Null safety>*


void fine
(dynamic message, [Object error, StackTrace stackTrace])


<p>Log message at level <a href="../../package-logging_logging/Level/FINE-constant.md">Level.FINE</a>.</p>

## Implementation

```dart
void fine(message, [Object error, StackTrace stackTrace]) =>
    log(Level.FINE, message, error, stackTrace);
```


