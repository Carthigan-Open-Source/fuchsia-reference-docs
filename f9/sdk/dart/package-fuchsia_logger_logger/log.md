


# log top-level property






    *[<Null safety>](https://dart.dev/null-safety)*


Logger log
  
_<span class="feature read / write">read / write</span>_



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
}();
```








