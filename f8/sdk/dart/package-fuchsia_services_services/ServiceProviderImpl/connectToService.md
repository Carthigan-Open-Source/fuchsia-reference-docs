


# connectToService method




    *[<Null safety>](https://dart.dev/null-safety)*



- @override

Future&lt;void> connectToService
(String serviceName, [Channel](../../zircon/Channel-class.md)? channel)





<p>See <code>fidl_fuchsia_sys.ServiceProvider#connectToService</code>.</p>



## Implementation

```dart
@override
Future<void> connectToService(String serviceName, Channel? channel) async {
  final connectorThunk = _connectorThunks[serviceName];
  if (connectorThunk != null) {
    connectorThunk(channel);
  } else {
    channel!.close();
  }
}
```







