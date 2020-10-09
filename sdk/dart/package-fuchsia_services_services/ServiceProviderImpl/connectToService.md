
# connectToService method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

[Future](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Future-class.html)&lt;void> connectToService
([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) serviceName, [Channel](../../zircon/Channel-class.md) channel)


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


