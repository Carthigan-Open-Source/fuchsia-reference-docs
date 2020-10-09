
# ProxyController&lt;T> constructor




ProxyController&lt;T>({[String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) $serviceName, [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) $interfaceName})

<p>Creates proxy controller.</p>
<p>Proxy controllers are not typically created directly. Instead, you
typically obtain a <a href="../../package-fidl_fidl/ProxyController-class.md">ProxyController&lt;T&gt;</a> object as the <code>Proxy&lt;T&gt;.ctrl</code>
property of a <code>TProxy</code> object.</p>

## Implementation

```dart
ProxyController({this.$serviceName, this.$interfaceName}) {
  _reader
    ..onReadable = _handleReadable
    ..onError = _handleError;
}
```


