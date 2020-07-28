
# proxyError method



void proxyError
([String](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/String-class.html) message)


<p>Complete the <a href="../../package-fidl_fidl/ProxyController/error.md">error</a> future with the given message.</p>

## Implementation

```dart
void proxyError(String message) {
  final fullMessage =
      &#39;Error in proxy with interface name [${$interfaceName}] and &#39;
      &#39;service name [${$serviceName}]: $message&#39;;
  print(fullMessage);
  if (!_errorCompleter.isCompleted) {
    error.whenComplete(() {
      _errorCompleter = Completer&lt;ProxyError&gt;();
    });
    _errorCompleter.complete(ProxyError(fullMessage));
  }
}
```


