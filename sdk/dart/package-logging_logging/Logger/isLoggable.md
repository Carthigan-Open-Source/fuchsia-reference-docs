
# isLoggable method



[bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) isLoggable
([Level](../../package-logging_logging/Level-class.md) value)


<p>Whether a message for <code>value</code>'s level is loggable in this logger.</p>

## Implementation

```dart
bool isLoggable(Level value) => (value >= level);
```


