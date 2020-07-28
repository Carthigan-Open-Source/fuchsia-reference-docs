
# deprecatedConnectToAgentService&lt;T> function



void deprecatedConnectToAgentService
&lt;T>([String](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/String-class.html) agentUrl, [AsyncProxy](../package-fidl_fidl/AsyncProxy-class.md)&lt;T> serviceProxy, {dynamic componentContextProxy})

<p>Connect to the service specified by <code>serviceProxy</code> and implemented by the
agent with <code>agentUrl</code>. Optionally, provide a <code>componentContextProxy</code> which
will be used to connect to the agent. If <code>agentUrl</code> is null then the framework
will attempt to automatically resolve an appropriate agent for the service.</p>
<p>The agent will be launched if it's not already running.</p>

## Implementation

```dart
void deprecatedConnectToAgentService&lt;T&gt;(String agentUrl, AsyncProxy&lt;T&gt; serviceProxy,
    {fidl_modular.ComponentContextProxy componentContextProxy}) {
  if (serviceProxy == null) {
    throw Exception(
        &#39;serviceProxy must not be null in call to connectToAgentService&#39;);
  }

  final serviceName = serviceProxy.ctrl.$serviceName;
  if (serviceName == null) {
    throw Exception(&quot;${serviceProxy.ctrl.$interfaceName}&#39;s &quot;
        &#39;proxyServiceController.\$serviceName must not be null. Check the FIDL &#39;
        &#39;file for a missing [Discoverable]&#39;);
  }

  final agentControllerProxy = fidl_modular.AgentControllerProxy();

  &#47;&#47; Creates an interface request and binds one of the channels. Binding this
  &#47;&#47; channel prior to connecting to the agent allows the developer to make
  &#47;&#47; proxy calls without awaiting for the connection to actually establish.
  final serviceProxyRequest = serviceProxy.ctrl.request();

  final agentServiceRequest = fidl_modular.AgentServiceRequest(
    serviceName: serviceName,
    channel: serviceProxyRequest.passChannel(),
    handler: agentUrl,
    agentController: agentControllerProxy.ctrl.request(),
  );

  serviceProxy.ctrl.whenClosed.then((_) {
    agentControllerProxy.ctrl.close();
  });

  componentContextProxy ??= getComponentContext();

  componentContextProxy
      .deprecatedConnectToAgentService(agentServiceRequest)
      .catchError((e) {
    log.shout(&#39;Failed to connect to agent service [$serviceName]&#39;, e);
  });
}
```


