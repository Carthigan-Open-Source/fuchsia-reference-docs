
# Incoming class


<p>Helper class to connect to incoming services.</p>
<p><a href="../package-fuchsia_services_services/Incoming-class.md">Incoming</a> is used to connect to the services exposed by a launched component.
The general pattern for launching and connecting to a service is:</p>
<pre class="language-dart"><code>final incoming = Incoming();
final launchInfo = LaunchInfo(
  url: serverUrl,
  directoryRequest: incoming.request().passChannel(),
);

final launcherProxy = LauncherProxy();
context.incoming.connectToService(launcherProxy);

launcherProxy.createComponent(launchInfo, ctrl);
final myProxy = MyProxy();
incoming.connectToService(myProxy);

incoming.close();
</code></pre>
<p>These services have been offered to this component by its parent or are
ambiently offered by the Component Framework.</p>


## Constructors

[Incoming](../package-fuchsia_services_services/Incoming/Incoming.md) ()

Initializes <a href="../package-fuchsia_services_services/Incoming-class.md">Incoming</a> with an unbound <code>DirectoryProxy</code> which can be used
to bind to a launched component's services.   
 

[Incoming.withDirectory](../package-fuchsia_services_services/Incoming/Incoming.withDirectory.md) (dynamic _dirProxy)

Initializes <a href="../package-fuchsia_services_services/Incoming-class.md">Incoming</a> with a <code>Directory</code> that should be bound to <code>/svc</code>
of this component. [...](../package-fuchsia_services_services/Incoming/Incoming.withDirectory.md)  
 


## Properties

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [close](../package-fuchsia_services_services/Incoming/close.md)() [Future](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Future-class.html)&lt;[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)>

Terminates connection and return Zircon status.   


##### [connectToService](../package-fuchsia_services_services/Incoming/connectToService.md)&lt;T>([AsyncProxy](../package-fidl_fidl/AsyncProxy-class.md)&lt;T> serviceProxy) void

Connects to the incoming service specified by <code>serviceProxy</code>. [...](../package-fuchsia_services_services/Incoming/connectToService.md)  


##### [connectToServiceByNameWithChannel](../package-fuchsia_services_services/Incoming/connectToServiceByNameWithChannel.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) serviceName, [Channel](../zircon/Channel-class.md) channel) void

Connects to the incoming service specified by <code>serviceName</code> through the
<code>channel</code> endpoint supplied by the caller. [...](../package-fuchsia_services_services/Incoming/connectToServiceByNameWithChannel.md)  


##### [connectToServiceWithChannel](../package-fuchsia_services_services/Incoming/connectToServiceWithChannel.md)&lt;T>([AsyncProxy](../package-fidl_fidl/AsyncProxy-class.md)&lt;T> serviceProxy, [Channel](../zircon/Channel-class.md) channel) void

Connects to the incoming service specified by <code>serviceProxy</code> through the
<code>channel</code> endpoint supplied by the caller. [...](../package-fuchsia_services_services/Incoming/connectToServiceWithChannel.md)  


##### [noSuchMethod](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [request](../package-fuchsia_services_services/Incoming/request.md)() [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md)

Takes ownership of the Directory's request object for binding
to another processes outgoing services. [...](../package-fuchsia_services_services/Incoming/request.md)  


##### [toString](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/toString.html)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_


## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_





