
# ChildViewConnection class

    *<Null safety>*

<p>A connection to a child view.  It can be used to construct a <a href="../package-fuchsia_scenic_flutter_child_view/ChildView-class.md">ChildView</a>
widget that will display the view's contents on their own layer.</p>


## Constructors

[ChildViewConnection](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/ChildViewConnection.md) (dynamic viewHolderToken, {dynamic viewRef, [ChildViewConnectionCallback](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnectionCallback.md)? onAvailable, [ChildViewConnectionCallback](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnectionCallback.md)? onUnavailable, [ChildViewConnectionStateCallback](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnectionStateCallback.md)? onStateChanged, bool usePlatformView: false})

Creates this connection from a ViewHolderToken.   
 


## Properties

##### [hashCode](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/hashCode.md) &#8594; int

The hash code for this object. [...](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/hashCode.md)  
_read-only, inherited_

##### [onAvailable](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/onAvailable.md) &#8594; [ChildViewConnectionCallback](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnectionCallback.md)?

Callback when the connection to child's view is established.   
_final_

##### [onStateChanged](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/onStateChanged.md) &#8594; [ChildViewConnectionStateCallback](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnectionStateCallback.md)?

Callback when the child view's state changes.   
_final_

##### [onUnavailable](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/onUnavailable.md) &#8594; [ChildViewConnectionCallback](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnectionCallback.md)?

Callback when the child's view is disconnected.   
_final_

##### [runtimeType](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [sceneHost](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/sceneHost.md) &#8594; dynamic

SceneHost used to reference and render content from a remote Scene.   
_read-only_

##### [usePlatformView](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/usePlatformView.md) &#8596; bool

Whether to use <code>PlatformView</code> feature of Flutter.   
_read / write_

##### [viewHolderToken](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/viewHolderToken.md) &#8594; dynamic

<code>ViewHolderToken</code> of the child view.   
_final_

##### [viewId](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/viewId.md) &#8594; int

Gets the view id from <a href="../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/viewHolderToken.md">viewHolderToken</a>.   
_read-only_

##### [viewRef](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/viewRef.md) &#8594; dynamic

The optional <code>ViewRef</code> of the view.   
_final_


## Methods

##### [connect](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/connect.md)({bool? hitTestable, bool? focusable}) Future&lt;void>

Called by <code>ChildViewRenderBox2</code> when the platform view is ready to
be initialized.   


##### [dispose](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/dispose.md)() void

Releases native resources held by <code>SceneHost</code> object in Flutter engine.   


##### [noSuchMethod](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/noSuchMethod.md)  
_inherited_

##### [requestFocus](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/requestFocus.md)() Future&lt;void>

Requests that focus be transferred to the remote Scene represented by
this connection.   


##### [setChildProperties](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/setChildProperties.md)(double width, double height, double insetTop, double insetRight, double insetBottom, double insetLeft, {bool focusable: true}) void

Sets properties on the remote Scene represented by this connection.   


##### [setViewProperties](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/setViewProperties.md)({bool? focusable: true, bool? hitTestable: true}) void

Sets properties on the remote Scene represented by this connection. [...](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/setViewProperties.md)  


##### [toString](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/toString.md)() String

Returns a string representation of this object.   
_inherited_


## Operators

##### [operator ==](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/operator_equals.md)(Object other) bool

The equality operator. [...](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/operator_equals.md)  
_inherited_





