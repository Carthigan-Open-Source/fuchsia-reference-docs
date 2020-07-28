
# setupLogger function



void setupLogger
({[String](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/String-class.html) name, [Level](../package-logging_logging/Level-class.md) level, [List](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/List-class.html)&lt;[String](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/String-class.html)> globalTags, [bool](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/bool-class.html) forceShowCodeLocation})

<p>Sets up the default logger for the current Dart application.</p>
<p>Every Dart application should call this <a href="../package-fuchsia_logger_logger/setupLogger.md">setupLogger</a> function in their main
before calling the actual log statements.</p>
<p>The provided <code>name</code> will be used for displaying the scope, and this name
will default to the last segment (i.e. basename) of the application url.</p>
<p>If <code>level</code> is provided, only the log messages of which level is greater than
equal to the provided <code>level</code> will be shown. If not provided, it defaults to
<a href="../package-logging_logging/Level/ALL-constant.md">Level.ALL</a>.</p>
<p>If <code>globalTags</code> is provided, these tags will be added to each message logged
via this logger. The system logger can only accept 5 tags with each log
record. Each record will include the name provided in the <a href="../package-fuchsia_logger_logger/setupLogger.md">setupLogger</a>
method, the name of the dart logger if it is not the root logger and the
code location if it is requested. Any tags that are over the maximum limit
that the system is allowed to receive will be dropped.</p>
<p>By default, the caller code location is automatically added in checked mode
and not in production mode, because it is relatively expensive to calculate
the code location. If <code>forceShowCodeLocation</code> is set to true, the location
will be added in production mode as well.</p>

## Implementation

```dart
void setupLogger({
  String name,
  Level level,
  List&lt;String&gt; globalTags,
  bool forceShowCodeLocation,
}) {
  &#47;&#47; set the log variable to the root logger and set the level to that
  &#47;&#47; specified by level. We do this so subsequent calls to the log method
  &#47;&#47; will not run the default setup method.
  log = Logger.root..level = level ?? Level.ALL;

  &#47;&#47; connect to the logger writer here. If log has already been called this
  &#47;&#47; method will be a noop. At this point, _logWriter will not be null
  _connectToLogWriterIfNeeded();

  final loggerBaseName = name ??
      Platform.script?.pathSegments?.lastWhere((_) =&gt; true, orElse: () =&gt; null);

  &#47;&#47; Tags get appended to each log statement. We put the name, if present
  &#47;&#47; as the first tag so it makes it easier to identify.
  &#47;&#47; We remove any null values before sending them to the logger
  final List&lt;String&gt; tags = []
    ..addAll(globalTags ?? const [])
    ..removeWhere((t) =&gt; t == null || t.isEmpty);

  bool inCheckedMode = false;
  assert(() {
    inCheckedMode = true;
    return true;
  }());

  _logWriter
    ..loggerBaseName = loggerBaseName
    ..globalTags = tags
    ..forceShowCodeLocation = forceShowCodeLocation ?? inCheckedMode;
}
```


