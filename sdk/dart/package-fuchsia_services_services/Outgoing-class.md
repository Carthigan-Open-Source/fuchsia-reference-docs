
# Outgoing class


<p>Helper class to publish outgoing services and other directories for debug
and control purposes</p>


## Constructors

[Outgoing](../package-fuchsia_services_services/Outgoing/Outgoing.md) ()

This will setup outgoing directory and add required
directories to root of this class. [...](../package-fuchsia_services_services/Outgoing/Outgoing.md)  
 


## Properties

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [addPublicService](../package-fuchsia_services_services/Outgoing/addPublicService.md)&lt;T>([Connector](../package-fuchsia_vfs_vfs/Connector.md)&lt;T> connector, [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) serviceName) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Add and publish a public service.
Will return ZX_OK if successful, else will return error status.   


##### [close](../package-fuchsia_services_services/Outgoing/close.md)() void

Closes root directory   


##### [ctrlDir](../package-fuchsia_services_services/Outgoing/ctrlDir.md)() [PseudoDir](../package-fuchsia_vfs_vfs/PseudoDir-class.md)

return ctrl directory which can be used to publish control information
for /hub and system.   


##### [debugDir](../package-fuchsia_services_services/Outgoing/debugDir.md)() [PseudoDir](../package-fuchsia_vfs_vfs/PseudoDir-class.md)

return debug directory which can be used to publish debug info to /hub   


##### [diagnosticsDir](../package-fuchsia_services_services/Outgoing/diagnosticsDir.md)() [PseudoDir](../package-fuchsia_vfs_vfs/PseudoDir-class.md)

return diagnostics directory which can be used to publish debug info to /hub   


##### [noSuchMethod](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [publicDir](../package-fuchsia_services_services/Outgoing/publicDir.md)() [PseudoDir](../package-fuchsia_vfs_vfs/PseudoDir-class.md)

return public directory which usually contains all published services.   


##### [rootDir](../package-fuchsia_services_services/Outgoing/rootDir.md)() [PseudoDir](../package-fuchsia_vfs_vfs/PseudoDir-class.md)

return root directory which can be used to host other directories
and extend this class.   


##### [serve](../package-fuchsia_services_services/Outgoing/serve.md)([InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request) void

Serves root dir to request channel and serve <code>fuchsia.io.Directory</code>
over it.   


##### [toString](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/toString.html)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_


## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_





