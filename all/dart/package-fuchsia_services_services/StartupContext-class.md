
# StartupContext class

    *<Null safety>*

<p>Context information that this component received at startup.</p>
<p>The <a href="../package-fuchsia_services_services/StartupContext-class.md">StartupContext</a> holds references to the services and connections that
the component was launched with. Authors can use the startup context to
access useful information for connecting to other components and interacting
with the framework.</p>


## Constructors

[StartupContext](../package-fuchsia_services_services/StartupContext/StartupContext.md) ({required [Incoming](../package-fuchsia_services_services/Incoming-class.md) incoming, required [Outgoing](../package-fuchsia_services_services/Outgoing-class.md) outgoing, [Handle](../zircon/Handle-class.md)? viewRef})

   
 

[StartupContext.fromStartupInfo](../package-fuchsia_services_services/StartupContext/StartupContext.fromStartupInfo.md) ()

Creates a startup context from the process startup info. [...](../package-fuchsia_services_services/StartupContext/StartupContext.fromStartupInfo.md)  
 _factory_


## Properties

##### [hashCode](../package-fuchsia_services_services/StartupContext/hashCode.md) &#8594; int

The hash code for this object. [...](../package-fuchsia_services_services/StartupContext/hashCode.md)  
_read-only, inherited_

##### [incoming](../package-fuchsia_services_services/StartupContext/incoming.md) &#8594; [Incoming](../package-fuchsia_services_services/Incoming-class.md)

Services that are available to this component. [...](../package-fuchsia_services_services/StartupContext/incoming.md)  
_final_

##### [outgoing](../package-fuchsia_services_services/StartupContext/outgoing.md) &#8594; [Outgoing](../package-fuchsia_services_services/Outgoing-class.md)

Services and data exposed to other components. [...](../package-fuchsia_services_services/StartupContext/outgoing.md)  
_final_

##### [runtimeType](../package-fuchsia_services_services/StartupContext/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [viewRef](../package-fuchsia_services_services/StartupContext/viewRef.md) &#8594; [Handle](../zircon/Handle-class.md)?

Handle of the <code>ViewRef</code> of this component. [...](../package-fuchsia_services_services/StartupContext/viewRef.md)  
_final_


## Methods

##### [noSuchMethod](../package-fuchsia_services_services/StartupContext/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-fuchsia_services_services/StartupContext/noSuchMethod.md)  
_inherited_

##### [toString](../package-fuchsia_services_services/StartupContext/toString.md)() String

Returns a string representation of this object.   
_inherited_


## Operators

##### [operator ==](../package-fuchsia_services_services/StartupContext/operator_equals.md)(Object other) bool

The equality operator. [...](../package-fuchsia_services_services/StartupContext/operator_equals.md)  
_inherited_





