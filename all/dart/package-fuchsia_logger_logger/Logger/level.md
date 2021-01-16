
# level property

    *<Null safety>*


[Level](../../package-fuchsia_logger_logger/Level-class.md) level
  


<p>Effective level considering the levels established in this logger's
parents (when <a href="../../package-fuchsia_logger_logger/hierarchicalLoggingEnabled.md">hierarchicalLoggingEnabled</a> is true).</p>

## Implementation

```dart
Level get level {
  Level effectiveLevel;

  if (parent == null) {
    // We're either the root logger or a detached logger.  Return our own
    // level.
    effectiveLevel = _level;
  } else if (!hierarchicalLoggingEnabled) {
    effectiveLevel = root._level;
  } else {
    effectiveLevel = _level ?? parent.level;
  }

  assert(effectiveLevel != null);
  return effectiveLevel;
}
```

level=
([Level](../../package-fuchsia_logger_logger/Level-class.md) value)  


<p>Override the level for this particular <a href="../../package-fuchsia_logger_logger/Logger-class.md">Logger</a> and its children.</p>

## Implementation

```dart
set level(Level value) {
  if (!hierarchicalLoggingEnabled && parent != null) {
    throw UnsupportedError(
        'Please set "hierarchicalLoggingEnabled" to true if you want to '
        'change the level on a non-root logger.');
  }
  _level = value;
}
```

