
# connectToServiceByNameWithChannel method



void connectToServiceByNameWithChannel
([String](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/String-class.html) serviceName, [Channel](../../zircon/Channel-class.md) channel)


<p>Connects to the incoming service specified by <code>serviceName</code> through the
<code>channel</code> endpoint supplied by the caller.</p>
<p>If the service provider is not willing or able to provide the requested
service, it should close the <code>channel</code>.</p>
<p>If this object is not bound via the <a href="../../package-fuchsia_services_services/Incoming/request.md">request</a> method before
this method is called an <a href="../../package-fuchsia_services_services/IncomingStateException-class.md">IncomingStateException</a> will be thrown.</p>

## Implementation

```dart
void connectToServiceByNameWithChannel(String serviceName, Channel channel) {
  if (serviceName == null) {
    throw Exception(
        &#39;serviceName must not be null. Check the FIDL file for a missing &#39;
        &#39;[Discoverable]&#39;);
  }
  if (channel == null) {
    throw ArgumentError.notNull(&#39;channel&#39;);
  }

  if (_dirProxy.ctrl.isUnbound) {
    throw IncomingStateException(
        &#39;The directory must be bound before trying to connect to a service. &#39;
        &#39;See [Incoming.request] for more information&#39;);
  }

  &#47;&#47; connection flags for service: can read &amp; write from target object.
  const int _openFlags = openRightReadable | openRightWritable;
  &#47;&#47; 0755
  const int _openMode = 0x1ED;

  _dirProxy.open(
      _openFlags, _openMode, serviceName, InterfaceRequest&lt;Node&gt;(channel));
}
```


