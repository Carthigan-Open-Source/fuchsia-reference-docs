
# shout method

    *<Null safety>*


void shout
(dynamic message, [Object error, StackTrace stackTrace])


<p>Log message at level <a href="../../package-fuchsia_logger_logger/Level/SHOUT-constant.md">Level.SHOUT</a>.</p>

## Implementation

```dart
void shout(message, [Object error, StackTrace stackTrace]) =>
    log(Level.SHOUT, message, error, stackTrace);
```


