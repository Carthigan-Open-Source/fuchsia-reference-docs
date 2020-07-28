
# connectToService method


- @override

[Future](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-async/Future-class.html)&lt;void> connectToService
([String](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/String-class.html) serviceName, [Channel](../../zircon/Channel-class.md) channel)


<p>See <code>fidl.ServiceProvider#connectToService</code>.</p>

## Implementation

```dart
@override
Future&lt;void&gt; connectToService(String serviceName, Channel channel) async {
  final connectorThunk = _connectorThunks[serviceName];
  if (connectorThunk != null) {
    connectorThunk(channel);
  } else {
    channel.close();
  }
}
```


