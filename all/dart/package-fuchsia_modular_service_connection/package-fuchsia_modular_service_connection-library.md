
# service_connection library

    *<Null safety>*


## Classes

##### [ComponentContext](../package-fuchsia_services_services/ComponentContext-class.md)

Context information that this component received at startup. [...](../package-fuchsia_services_services/ComponentContext-class.md)

##### [Incoming](../package-fuchsia_services_services/Incoming-class.md)

Helper class to connect to incoming services. [...](../package-fuchsia_services_services/Incoming-class.md)

##### [Outgoing](../package-fuchsia_services_services/Outgoing-class.md)

Helper class to publish outgoing services and other directories for debug
and control purposes 

##### [ServiceProviderImpl](../package-fuchsia_services_services/ServiceProviderImpl-class.md)

The <a href="../package-fuchsia_services_services/ServiceProviderImpl-class.md">ServiceProviderImpl</a> is a concrete implementation of the
<code>fidl.ServiceProvider</code> interface. 

##### [StartupContext](../package-fuchsia_services_services/StartupContext-class.md)

Context information that this component received at startup. [...](../package-fuchsia_services_services/StartupContext-class.md)






## Functions

##### [connectToAgentService](../package-fuchsia_modular_service_connection/connectToAgentService.md)&lt;T>(String agentUrl, [AsyncProxy](../package-fidl_fidl/AsyncProxy-class.md)&lt;T> serviceProxy, {dynamic componentContextProxy}) void

TODO(fxbug.dev/49976): Remove this once clients have been migrated
to use deprecatedConnectToAgentService().   


##### [deprecatedConnectToAgentService](../package-fuchsia_modular_service_connection/deprecatedConnectToAgentService.md)&lt;T>(String? agentUrl, [AsyncProxy](../package-fidl_fidl/AsyncProxy-class.md)&lt;T>? serviceProxy, {dynamic componentContextProxy}) void

Connect to the service specified by <code>serviceProxy</code> and implemented by the
agent with <code>agentUrl</code>. Optionally, provide a <code>componentContextProxy</code> which
will be used to connect to the agent. If <code>agentUrl</code> is null then the framework
will attempt to automatically resolve an appropriate agent for the service. [...](../package-fuchsia_modular_service_connection/deprecatedConnectToAgentService.md)  





## Exceptions / Errors

##### [IncomingStateException](../package-fuchsia_services_services/IncomingStateException-class.md)

An Exception that can be thrown if the <a href="../package-fuchsia_services_services/Incoming-class.md">Incoming</a> object is in
a bad state. 


