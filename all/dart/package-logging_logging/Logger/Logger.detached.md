
# Logger.detached constructor




Logger.detached([String](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/String-class.html) name)

<p>Creates a new detached <a href="../../package-logging_logging/Logger-class.md">Logger</a>.</p>
<p>Returns a new <a href="../../package-logging_logging/Logger-class.md">Logger</a> instance (unlike <code>new Logger</code>, which returns a
<a href="../../package-logging_logging/Logger-class.md">Logger</a> singleton), which doesn't have any parent or children,
and is not a part of the global hierarchical loggers structure.</p>
<p>It can be useful when you just need a local short-living logger,
which you'd like to be garbage-collected later.</p>

## Implementation

```dart
factory Logger.detached(String name) =&gt;
    Logger._internal(name, null, &lt;String, Logger&gt;{});
```


