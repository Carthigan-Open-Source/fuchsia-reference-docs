
# Agent class


<p>Agent is a globally available object which simplifies common tasks that
agent developers will face. At a high level, it is a wrapper around the
<code>agent_context.fidl</code> and <code>agent.fidl</code> interface.</p>


## Constructors

[Agent](../package-fuchsia_modular_agent/Agent/Agent.md) ()

Initializes the shared <a href="../package-fuchsia_modular_agent/Agent-class.md">Agent</a> instance.   
 _factory_


## Properties

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [exposeService](../package-fuchsia_modular_agent/Agent/exposeService.md)&lt;T extends [Service](../package-fidl_fidl/Service-class.md)>([FutureOr](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/FutureOr-class.html)&lt;T> serviceImpl) void

Associate <code>serviceImpl</code> to this <a href="../package-fuchsia_modular_agent/Agent-class.md">Agent</a> and exposes it to the rest of the
system so that it can be discovered and connected to. Notice that
<code>serviceImpl</code> is of type <code>FutureOr&lt;T&gt;</code>, where <code>T</code> represents the service
type, to enable the ability to wait for any asynchronous operations to
finish before initializing and exposing the service. [...](../package-fuchsia_modular_agent/Agent/exposeService.md)  


##### [exposeServiceProvider](../package-fuchsia_modular_agent/Agent/exposeServiceProvider.md)&lt;T extends [Service](../package-fidl_fidl/Service-class.md)>([ServiceProvider](../package-fuchsia_modular_agent/ServiceProvider.md)&lt;T> serviceProvider, [ServiceData](../package-fidl_fidl/ServiceData-class.md)&lt;T> serviceData) void

Similar to <code>#exposeService</code> but instead of passing the service
implementation directly, pass a provider function that can be invoked
asynchronously, when a request is received, to provide the service
implementation at run time. [...](../package-fuchsia_modular_agent/Agent/exposeServiceProvider.md)  


##### [noSuchMethod](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [toString](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/toString.html)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_


## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_





