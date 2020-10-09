
# ServiceProviderImpl class


<p>The <a href="../package-fuchsia_services_services/ServiceProviderImpl-class.md">ServiceProviderImpl</a> is a concrete implementation of the
<code>fidl.ServiceProvider</code> interface.</p>


## Constructors

[ServiceProviderImpl](../package-fuchsia_services_services/ServiceProviderImpl/ServiceProviderImpl.md) ()

   
 


## Properties

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [addServiceForName](../package-fuchsia_services_services/ServiceProviderImpl/addServiceForName.md)&lt;T>(void connector([InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md)&lt;T>), [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) serviceName) void

Registers the <code>connector</code> function with the given <code>serviceName</code>. The
<code>connector</code> function is invoked when the service provider is asked by
the framework to connect to the service in the <a href="../package-fuchsia_services_services/ServiceProviderImpl/connectToService.md">connectToService</a> method.   


##### [bind](../package-fuchsia_services_services/ServiceProviderImpl/bind.md)([InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) interfaceRequest) void

Binds this object to the <code>interfaceRequest</code>.   


##### [close](../package-fuchsia_services_services/ServiceProviderImpl/close.md)() void

Closes the connection to the underlying binding.   


##### [connectToService](../package-fuchsia_services_services/ServiceProviderImpl/connectToService.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) serviceName, [Channel](../zircon/Channel-class.md) channel) [Future](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Future-class.html)&lt;void>

See <code>fidl.ServiceProvider#connectToService</code>.   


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





