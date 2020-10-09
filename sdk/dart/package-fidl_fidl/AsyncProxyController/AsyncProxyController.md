
# AsyncProxyController&lt;T> constructor




AsyncProxyController&lt;T>({[String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) $serviceName, [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) $interfaceName})

<p>Creates proxy controller.</p>
<p>Proxy controllers are not typically created directly. Instead, you
typically obtain an <a href="../../package-fidl_fidl/AsyncProxyController-class.md">AsyncProxyController&lt;T&gt;</a> object as the <code>AsyncProxy&lt;T&gt;.ctrl</code>
property of a <code>TProxy</code> object.</p>

## Implementation

```dart
AsyncProxyController({this.$serviceName, this.$interfaceName}) {
  _reader
    ..onReadable = _handleReadable
    ..onError = _handleError;
  whenClosed.then((_) {
    for (final Completer completer in _completerMap.values) {
      if (!completer.isCompleted) {
        completer.completeError(FidlError(
            'AsyncProxyController<${$interfaceName}> connection closed'));
      }
    }
    _completerMap.clear();
  }, onError: (_) {
    // Ignore errors.
  });
}
```


