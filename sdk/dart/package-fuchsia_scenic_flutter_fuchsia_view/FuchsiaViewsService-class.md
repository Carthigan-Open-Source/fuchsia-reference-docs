
# FuchsiaViewsService class

    *<Null safety>*

<p>Defines a singleton <code>PlatformViewChannel</code> used to create and control
Fuchsia specific platform views.</p>



## Properties

##### [hashCode](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewsService/hashCode.md) &#8594; int

The hash code for this object. [...](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewsService/hashCode.md)  
_read-only, inherited_

##### [platformViewChannel](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewsService/platformViewChannel.md) &#8594; dynamic

The <code>MethodChannel</code> used to communicate with Flutter Embedder.   
_@visibleForTesting, read-only_

##### [runtimeType](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewsService/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [createView](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewsService/createView.md)(int viewId, {bool hitTestable: true, bool focusable: true, dynamic viewOcclusionHint: Rect.zero}) Future&lt;void>

Creates a platform view with <code>viewId</code> and given properties.   


##### [deregister](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewsService/deregister.md)(int viewId) void

Deregister existing <code>MethodCall</code> handler for a given <code>viewId</code>.   


##### [destroyView](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewsService/destroyView.md)(int viewId) Future&lt;void>

Destroys the platform view associated with <code>viewId</code>.   


##### [noSuchMethod](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewsService/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewsService/noSuchMethod.md)  
_inherited_

##### [register](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewsService/register.md)(int viewId, Future handler(dynamic call)) void

Register a <code>MethodCall</code> handler for a given <code>viewId</code>.   


##### [requestFocus](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewsService/requestFocus.md)(int viewRef) Future&lt;void>

Requests that focus be transferred to the remote Scene represented by
this connection.   


##### [toString](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewsService/toString.md)() String

Returns a string representation of this object.   
_inherited_

##### [updateView](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewsService/updateView.md)(int viewId, {bool hitTestable: true, bool focusable: true, dynamic viewOcclusionHint: Rect.zero}) Future&lt;void>

Updates view properties of the platform view associated with <code>viewId</code>.   



## Operators

##### [operator ==](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewsService/operator_equals.md)(Object other) bool

The equality operator. [...](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewsService/operator_equals.md)  
_inherited_


## Static Properties

##### [instance](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewsService/instance.md) &#8594; [FuchsiaViewsService](../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewsService-class.md)

   
_final_




