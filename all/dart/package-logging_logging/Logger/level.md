
# level property



[Level](../../package-logging_logging/Level-class.md) level
  


<p>Effective level considering the levels established in this logger's
parents (when <a href="../../package-logging_logging/hierarchicalLoggingEnabled.md">hierarchicalLoggingEnabled</a> is true).</p>

## Implementation

```dart
Level get level {
  Level effectiveLevel;

  if (parent == null) {
    &#47;&#47; We&#39;re either the root logger or a detached logger.  Return our own
    &#47;&#47; level.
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
([Level](../../package-logging_logging/Level-class.md) value)  


<p>Override the level for this particular <a href="../../package-logging_logging/Logger-class.md">Logger</a> and its children.</p>

## Implementation

```dart
set level(Level value) {
  if (!hierarchicalLoggingEnabled &amp;&amp; parent != null) {
    throw UnsupportedError(
        &#39;Please set &quot;hierarchicalLoggingEnabled&quot; to true if you want to &#39;
        &#39;change the level on a non-root logger.&#39;);
  }
  _level = value;
}
```

