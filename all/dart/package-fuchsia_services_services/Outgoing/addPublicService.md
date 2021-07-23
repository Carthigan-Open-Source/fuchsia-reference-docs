


# addPublicService&lt;T> method




    *[<Null safety>](https://dart.dev/null-safety)*




int addPublicService
&lt;T>([Connector](../../package-fuchsia_vfs_vfs/Connector.md)&lt;T> connector, String serviceName)





<p>Add and publish a public service.
Will return ZX_OK if successful, else will return error status.</p>



## Implementation

```dart
int addPublicService<T>(vfs.Connector<T> connector, String serviceName) {
  _ensureNotClosed();
  var service = vfs.Service.withConnector(connector);
  int status = _public.addNode(serviceName, service);
  return status;
}
```







