
# connectToService method

    *<Null safety>*

- @override

Future&lt;void> connectToService
(String serviceName, dynamic channel)


<p>See <code>fidl.ServiceProvider#connectToService</code>.</p>

## Implementation

```dart
@override
Future<void> connectToService(String serviceName, Channel channel) async {
  final connectorThunk = _connectorThunks[serviceName];
  if (connectorThunk != null) {
    connectorThunk(channel);
  } else {
    channel.close();
  }
}
```


