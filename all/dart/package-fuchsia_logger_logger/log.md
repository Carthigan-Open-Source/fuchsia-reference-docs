
# log top-level property

    *<Null safety>*

[Logger](../package-fuchsia_logger_logger/Logger-class.md) log
  
_read / write_

<p>The logger instance in which logs will be written.</p>
<p>This logger will connect to the Fuchsia system logger when running
on a Fuchsia device and will write to stdout when not.
When running on a Fuchsia device logs can be viewed by running
<code>fx syslog</code>.</p>

## Implementation

```dart
Logger log = () {
  _connectToLogWriterIfNeeded();
  print(_warningMessage);

  return Logger.root;
}()
```



