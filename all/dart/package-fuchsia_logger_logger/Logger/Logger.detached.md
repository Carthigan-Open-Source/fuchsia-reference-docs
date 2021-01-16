
# Logger.detached constructor

    *<Null safety>*



Logger.detached(String name)

<p>Creates a new detached <a href="../../package-fuchsia_logger_logger/Logger-class.md">Logger</a>.</p>
<p>Returns a new <a href="../../package-fuchsia_logger_logger/Logger-class.md">Logger</a> instance (unlike <code>new Logger</code>, which returns a
<a href="../../package-fuchsia_logger_logger/Logger-class.md">Logger</a> singleton), which doesn't have any parent or children,
and is not a part of the global hierarchical loggers structure.</p>
<p>It can be useful when you just need a local short-living logger,
which you'd like to be garbage-collected later.</p>

## Implementation

```dart
factory Logger.detached(String name) =>
    Logger._internal(name, null, <String, Logger>{});
```


