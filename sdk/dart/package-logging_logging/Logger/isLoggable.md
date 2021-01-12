
# isLoggable method

    *<Null safety>*


bool isLoggable
([Level](../../package-logging_logging/Level-class.md) value)


<p>Whether a message for <code>value</code>'s level is loggable in this logger.</p>

## Implementation

```dart
bool isLoggable(Level value) => (value >= level);
```


