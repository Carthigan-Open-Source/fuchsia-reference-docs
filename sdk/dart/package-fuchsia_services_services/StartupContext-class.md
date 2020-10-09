
# StartupContext class


<p>Context information that this component received at startup.</p>
<p>The <a href="../package-fuchsia_services_services/StartupContext-class.md">StartupContext</a> holds references to the services and connections that
the component was launched with. Authors can use the startup context to
access useful information for connecting to other components and interacting
with the framework.</p>


## Constructors

[StartupContext.fromStartupInfo](../package-fuchsia_services_services/StartupContext/StartupContext.fromStartupInfo.md) ()

Creates a startup context from the process startup info. [...](../package-fuchsia_services_services/StartupContext/StartupContext.fromStartupInfo.md)  
 _factory_


## Properties

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [incoming](../package-fuchsia_services_services/StartupContext/incoming.md) &#8594; [Incoming](../package-fuchsia_services_services/Incoming-class.md)

Services that are available to this component. [...](../package-fuchsia_services_services/StartupContext/incoming.md)  
_final_

##### [outgoing](../package-fuchsia_services_services/StartupContext/outgoing.md) &#8594; [Outgoing](../package-fuchsia_services_services/Outgoing-class.md)

Services and data exposed to other components. [...](../package-fuchsia_services_services/StartupContext/outgoing.md)  
_final_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_

##### [viewRef](../package-fuchsia_services_services/StartupContext/viewRef.md) &#8594; [Handle](../zircon/Handle-class.md)

Handle of the <code>ViewRef</code> of this component. [...](../package-fuchsia_services_services/StartupContext/viewRef.md)  
_final_


## Methods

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





