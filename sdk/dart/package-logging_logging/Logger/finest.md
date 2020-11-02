
# finest method

    *<Null safety>*


void finest
(dynamic message, [Object error, StackTrace stackTrace])


<p>Log message at level <a href="../../package-logging_logging/Level/FINEST-constant.md">Level.FINEST</a>.</p>

## Implementation

```dart
void finest(message, [Object error, StackTrace stackTrace]) =>
    log(Level.FINEST, message, error, stackTrace);
```


