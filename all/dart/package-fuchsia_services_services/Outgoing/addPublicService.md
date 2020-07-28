
# addPublicService&lt;T> method



[int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) addPublicService
&lt;T>([Connector](../../package-fuchsia_vfs_vfs/Connector.md)&lt;T> connector, [String](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/String-class.html) serviceName)


<p>Add and publish a public service.
Will return ZX_OK if successful, else will return error status.</p>

## Implementation

```dart
int addPublicService&lt;T&gt;(vfs.Connector&lt;T&gt; connector, String serviceName) {
  _ensureNotClosed();
  var service = vfs.Service.withConnector(connector);
  int status = _public.addNode(serviceName, service);
  return status;
}
```


