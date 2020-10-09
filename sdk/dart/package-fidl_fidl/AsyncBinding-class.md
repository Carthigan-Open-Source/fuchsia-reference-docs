
# AsyncBinding&lt;T> class


<p>Listens for messages and dispatches them to an implementation of <code>T</code>.</p>


## Constructors

[AsyncBinding](../package-fidl_fidl/AsyncBinding/AsyncBinding.md) ([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) $interfaceName)

Creates a binding object in an unbound state. [...](../package-fidl_fidl/AsyncBinding/AsyncBinding.md)  
 


## Properties

##### [$interfaceName](../package-fidl_fidl/AsyncBinding/$interfaceName.md) &#8594; [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

The name of the interface <code>T</code> as a string. [...](../package-fidl_fidl/AsyncBinding/$interfaceName.md)  
_final_

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [impl](../package-fidl_fidl/AsyncBinding/impl.md) &#8594; T

The implementation of <code>T</code> bound using this object. [...](../package-fidl_fidl/AsyncBinding/impl.md)  
_read-only_

##### [isBound](../package-fidl_fidl/AsyncBinding/isBound.md) &#8594; [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

Is this interface bound?   
_read-only, inherited_

##### [isClosed](../package-fidl_fidl/AsyncBinding/isClosed.md) &#8594; [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

Is this interface closed?   
_read-only, inherited_

##### [isUnbound](../package-fidl_fidl/AsyncBinding/isUnbound.md) &#8594; [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

Is this interface unbound?   
_read-only, inherited_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_

##### [state](../package-fidl_fidl/AsyncBinding/state.md) &#8596; [InterfaceState](../package-fidl_fidl/InterfaceState-class.md)

Gets the current state.   
_@protected, read / write, inherited_

##### [stateChanges](../package-fidl_fidl/AsyncBinding/stateChanges.md) &#8594; [Stream](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Stream-class.html)&lt;[InterfaceState](../package-fidl_fidl/InterfaceState-class.md)>

A stream of state changes.   
_read-only, inherited_

##### [whenBound](../package-fidl_fidl/AsyncBinding/whenBound.md) &#8594; [Future](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Future-class.html)&lt;void>

A future that completes when the interface becomes bound.   
_read-only, inherited_

##### [whenClosed](../package-fidl_fidl/AsyncBinding/whenClosed.md) &#8594; [Future](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Future-class.html)&lt;void>

A future that completes when the interface is closed.   
_read-only, inherited_


## Methods

##### [bind](../package-fidl_fidl/AsyncBinding/bind.md)(T impl, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) interfaceRequest) void

Binds the given implementation to the given interface request. [...](../package-fidl_fidl/AsyncBinding/bind.md)  


##### [close](../package-fidl_fidl/AsyncBinding/close.md)([[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) statusCode]) void

Close the bound channel. [...](../package-fidl_fidl/AsyncBinding/close.md)  


##### [handleMessage](../package-fidl_fidl/AsyncBinding/handleMessage.md)([Message](../package-fidl_fidl/Message-class.md) message, [MessageSink](../package-fidl_fidl/MessageSink.md) respond) void

Decodes the given message and dispatches the decoded message to <a href="../package-fidl_fidl/AsyncBinding/impl.md">impl</a>. [...](../package-fidl_fidl/AsyncBinding/handleMessage.md)  
_@protected_

##### [noSuchMethod](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [sendMessage](../package-fidl_fidl/AsyncBinding/sendMessage.md)([Message](../package-fidl_fidl/Message-class.md) response) void

Sends the given message over the bound channel. [...](../package-fidl_fidl/AsyncBinding/sendMessage.md)  


##### [toString](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/toString.html)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_

##### [unbind](../package-fidl_fidl/AsyncBinding/unbind.md)() [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md)&lt;T>

Unbinds <a href="../package-fidl_fidl/AsyncBinding/impl.md">impl</a> and returns the unbound channel as an interface request. [...](../package-fidl_fidl/AsyncBinding/unbind.md)  


##### [wrap](../package-fidl_fidl/AsyncBinding/wrap.md)(T impl) [InterfaceHandle](../package-fidl_fidl/InterfaceHandle-class.md)&lt;T>

Returns an interface handle whose peer is bound to the given object. [...](../package-fidl_fidl/AsyncBinding/wrap.md)  



## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_





