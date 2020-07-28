
# connectToService&lt;T> method



void connectToService
&lt;T>([AsyncProxy](../../package-fidl_fidl/AsyncProxy-class.md)&lt;T> serviceProxy)


<p>Connects to the incoming service specified by <code>serviceProxy</code>.</p>
<p>If this object is not bound via the <a href="../../package-fuchsia_services_services/Incoming/request.md">request</a> method before
this method is called an <a href="../../package-fuchsia_services_services/IncomingStateException-class.md">IncomingStateException</a> will be thrown.</p>

## Implementation

```dart
void connectToService&lt;T&gt;(AsyncProxy&lt;T&gt; serviceProxy) {
  if (serviceProxy == null) {
    throw ArgumentError.notNull(&#39;serviceProxy&#39;);
  }
  final String serviceName = serviceProxy.ctrl.$serviceName;
  if (serviceName == null) {
    throw Exception(
        &quot;${serviceProxy.ctrl.$interfaceName}&#39;s controller.\$serviceName must &quot;
        &#39;not be null. Check the FIDL file for a missing [Discoverable]&#39;);
  }

  &#47;&#47; Creates an interface request and binds one of the channels. Binding this
  &#47;&#47; channel prior to connecting to the agent allows the developer to make
  &#47;&#47; proxy calls without awaiting for the connection to actually establish.
  final serviceProxyRequest = serviceProxy.ctrl.request();

  connectToServiceByNameWithChannel(
      serviceName, serviceProxyRequest.passChannel());
}
```


