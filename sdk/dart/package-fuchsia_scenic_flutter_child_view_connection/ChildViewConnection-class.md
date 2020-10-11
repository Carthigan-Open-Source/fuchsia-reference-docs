
# ChildViewConnection class


<p>A connection to a child view.  It can be used to construct a <a href="../package-fuchsia_scenic_flutter_child_view/ChildView-class.md">ChildView</a>
widget that will display the view's contents on their own layer.</p>


## Constructors

[ChildViewConnection](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/ChildViewConnection.md) (dynamic viewHolderToken, {dynamic viewRef, [ChildViewConnectionCallback](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnectionCallback.md) onAvailable, [ChildViewConnectionCallback](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnectionCallback.md) onUnavailable, [ChildViewConnectionStateCallback](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnectionStateCallback.md) onStateChanged, [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) usePlatformView: false})

Creates this connection from a ViewHolderToken.   
 


## Properties

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [onAvailable](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/onAvailable.md) &#8594; [ChildViewConnectionCallback](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnectionCallback.md)

Callback when the connection to child's view is established.   
_final_

##### [onStateChanged](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/onStateChanged.md) &#8594; [ChildViewConnectionStateCallback](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnectionStateCallback.md)

Callback when the child view's state changes.   
_final_

##### [onUnavailable](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/onUnavailable.md) &#8594; [ChildViewConnectionCallback](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnectionCallback.md)

Callback when the child's view is disconnected.   
_final_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_

##### [sceneHost](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/sceneHost.md) &#8594; dynamic

SceneHost used to reference and render content from a remote Scene.   
_read-only_

##### [usePlatformView](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/usePlatformView.md) &#8596; [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

Whether to use <code>PlatformView</code> feature of Flutter.   
_read / write_

##### [viewHolderToken](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/viewHolderToken.md) &#8594; dynamic

<code>ViewHolderToken</code> of the child view.   
_final_

##### [viewId](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/viewId.md) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Gets the view id from <a href="../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/viewHolderToken.md">viewHolderToken</a>.   
_read-only_

##### [viewRef](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/viewRef.md) &#8594; dynamic

The optional <code>ViewRef</code> of the view.   
_final_


## Methods

##### [connect](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/connect.md)({[bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) hitTestable, [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) focusable}) [Future](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Future-class.html)&lt;void>

Called by <code>ChildViewRenderBox2</code> when the platform view is ready to
be initialized.   


##### [dispose](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/dispose.md)() void

Releases native resources held by <code>SceneHost</code> object in Flutter engine.   


##### [noSuchMethod](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [requestFocus](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/requestFocus.md)() [Future](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Future-class.html)&lt;void>

Requests that focus be transferred to the remote Scene represented by
this connection.   


##### [setChildProperties](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/setChildProperties.md)([double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html) width, [double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html) height, [double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html) insetTop, [double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html) insetRight, [double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html) insetBottom, [double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html) insetLeft, {[bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) focusable: true}) void

Sets properties on the remote Scene represented by this connection.   


##### [setViewProperties](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/setViewProperties.md)({[bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) focusable: true, [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) hitTestable: true}) void

Sets properties on the remote Scene represented by this connection. [...](../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/setViewProperties.md)  


##### [toString](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/toString.html)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_


## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_





