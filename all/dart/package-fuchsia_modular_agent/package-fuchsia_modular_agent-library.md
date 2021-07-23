


# agent library






    *[<Null safety>](https://dart.dev/null-safety)*



<p>A collection of utilities simplifying Agent interactions.</p>


## Classes

##### [Agent](../package-fuchsia_modular_agent/Agent-class.md)



Agent is a globally available object which simplifies common tasks that
agent developers will face. At a high level, it is a wrapper around the
<code>agent_context.fidl</code> and <code>agent.fidl</code> interface. 









## Typedefs


    ##### [ServiceProvider](../package-fuchsia_modular_agent/ServiceProvider.md)&lt;{T extends [Service](../package-fidl_fidl/Service-class.md)}> = FutureOr&lt;T>? Function()
    


    The service provider function that is responsible to return a service that
will be exposed upon receiving a service request. Where <code>T</code> represents the
service type.   
    









