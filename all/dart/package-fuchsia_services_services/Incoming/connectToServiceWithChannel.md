
# connectToServiceWithChannel&lt;T> method



void connectToServiceWithChannel
&lt;T>([AsyncProxy](../../package-fidl_fidl/AsyncProxy-class.md)&lt;T> serviceProxy, [Channel](../../zircon/Channel-class.md) channel)


<p>Connects to the incoming service specified by <code>serviceProxy</code> through the
<code>channel</code> endpoint supplied by the caller.</p>
<p>If the service provider is not willing or able to provide the requested
service, it should close the <code>channel</code>.</p>
<p>If this object is not bound via the <a href="../../package-fuchsia_services_services/Incoming/request.md">request</a> method before
this method is called an <a href="../../package-fuchsia_services_services/IncomingStateException-class.md">IncomingStateException</a> will be thrown.</p>

## Implementation

```dart
void connectToServiceWithChannel&lt;T&gt;(
    AsyncProxy&lt;T&gt; serviceProxy, Channel channel) {
  if (serviceProxy == null) {
    throw ArgumentError.notNull(&#39;serviceProxy&#39;);
  }
  if (channel == null) {
    throw ArgumentError.notNull(&#39;channel&#39;);
  }
  final String serviceName = serviceProxy.ctrl.$serviceName;
  if (serviceName == null) {
    throw Exception(
        &quot;${serviceProxy.ctrl.$interfaceName}&#39;s controller.\$serviceName must &quot;
        &#39;not be null. Check the FIDL file for a missing [Discoverable]&#39;);
  }
  connectToServiceByNameWithChannel(serviceName, channel);
}
```


