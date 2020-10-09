
# Binding&lt;T> class


<p>Listens for messages and dispatches them to an implementation of T.</p>


## Constructors

[Binding](../package-fidl_fidl/Binding/Binding.md) ()

Creates a binding object in an unbound state. [...](../package-fidl_fidl/Binding/Binding.md)  
 


## Properties

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [impl](../package-fidl_fidl/Binding/impl.md) &#8594; T

The implementation of <code>T</code> bound using this object. [...](../package-fidl_fidl/Binding/impl.md)  
_read-only_

##### [isBound](../package-fidl_fidl/Binding/isBound.md) &#8594; [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

Whether this object is bound to a channel. [...](../package-fidl_fidl/Binding/isBound.md)  
_read-only_

##### [onBind](../package-fidl_fidl/Binding/onBind.md) &#8596; _VoidCallback

Event for binding.   
_read / write_

##### [onClose](../package-fidl_fidl/Binding/onClose.md) &#8596; _VoidCallback

Event for when the binding is closed.   
_read / write_

##### [onConnectionError](../package-fidl_fidl/Binding/onConnectionError.md) &#8596; _VoidCallback

Called when the channel underneath closes.   
_read / write_

##### [onUnbind](../package-fidl_fidl/Binding/onUnbind.md) &#8596; _VoidCallback

Event for unbinding.   
_read / write_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [bind](../package-fidl_fidl/Binding/bind.md)(T impl, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md)&lt;T> interfaceRequest) void

Binds the given implementation to the given interface request. [...](../package-fidl_fidl/Binding/bind.md)  


##### [close](../package-fidl_fidl/Binding/close.md)() void

Close the bound channel. [...](../package-fidl_fidl/Binding/close.md)  


##### [handleMessage](../package-fidl_fidl/Binding/handleMessage.md)([Message](../package-fidl_fidl/Message-class.md) message, [MessageSink](../package-fidl_fidl/MessageSink.md) respond) void

Decodes the given message and dispatches the decoded message to <a href="../package-fidl_fidl/Binding/impl.md">impl</a>. [...](../package-fidl_fidl/Binding/handleMessage.md)  
_@protected_

##### [noSuchMethod](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [sendMessage](../package-fidl_fidl/Binding/sendMessage.md)([Message](../package-fidl_fidl/Message-class.md) response) void

Sends the given message over the bound channel. [...](../package-fidl_fidl/Binding/sendMessage.md)  


##### [toString](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/toString.html)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_

##### [unbind](../package-fidl_fidl/Binding/unbind.md)() [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md)&lt;T>

Unbinds <a href="../package-fidl_fidl/Binding/impl.md">impl</a> and returns the unbound channel as an interface request. [...](../package-fidl_fidl/Binding/unbind.md)  


##### [wrap](../package-fidl_fidl/Binding/wrap.md)(T impl) [InterfaceHandle](../package-fidl_fidl/InterfaceHandle-class.md)&lt;T>

Returns an interface handle whose peer is bound to the given object. [...](../package-fidl_fidl/Binding/wrap.md)  



## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_





