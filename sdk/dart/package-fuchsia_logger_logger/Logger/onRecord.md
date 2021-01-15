
# onRecord property

    *<Null safety>*


Stream&lt;[LogRecord](../../package-fuchsia_logger_logger/LogRecord-class.md)> onRecord
  


<p>Returns a stream of messages added to this <a href="../../package-fuchsia_logger_logger/Logger-class.md">Logger</a>.</p>
<p>You can listen for messages using the standard stream APIs, for instance:</p>
<pre class="language-dart"><code class="language-dart">logger.onRecord.listen((record) { ... });
</code></pre>

## Implementation

```dart
Stream<LogRecord> get onRecord => _getStream();
```


