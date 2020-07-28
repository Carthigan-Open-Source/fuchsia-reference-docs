
# onRecord property



[Stream](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-async/Stream-class.html)&lt;[LogRecord](../../package-logging_logging/LogRecord-class.md)> onRecord
  


<p>Returns a stream of messages added to this <a href="../../package-logging_logging/Logger-class.md">Logger</a>.</p>
<p>You can listen for messages using the standard stream APIs, for instance:</p>
<pre class="language-dart"><code class="language-dart">logger.onRecord.listen((record) { ... });
</code></pre>

## Implementation

```dart
Stream&lt;LogRecord&gt; get onRecord =&gt; _getStream();
```


