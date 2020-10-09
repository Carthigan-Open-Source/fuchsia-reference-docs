
# AsyncProxyController&lt;T> class


<p>A controller for Future based proxies.</p>


## Constructors

[AsyncProxyController](../package-fidl_fidl/AsyncProxyController/AsyncProxyController.md) ({[String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) $serviceName, [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) $interfaceName})

Creates proxy controller. [...](../package-fidl_fidl/AsyncProxyController/AsyncProxyController.md)  
 


## Properties

##### [$interfaceName](../package-fidl_fidl/AsyncProxyController/$interfaceName.md) &#8594; [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

The name of the interface of <code>T</code>. [...](../package-fidl_fidl/AsyncProxyController/$interfaceName.md)  
_final_

##### [$serviceName](../package-fidl_fidl/AsyncProxyController/$serviceName.md) &#8594; [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

The service name associated with <code>T</code>, if any. [...](../package-fidl_fidl/AsyncProxyController/$serviceName.md)  
_final_

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [isBound](../package-fidl_fidl/AsyncProxyController/isBound.md) &#8594; [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

Is this interface bound?   
_read-only, inherited_

##### [isClosed](../package-fidl_fidl/AsyncProxyController/isClosed.md) &#8594; [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

Is this interface closed?   
_read-only, inherited_

##### [isUnbound](../package-fidl_fidl/AsyncProxyController/isUnbound.md) &#8594; [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

Is this interface unbound?   
_read-only, inherited_

##### [onEpitaphReceived](../package-fidl_fidl/AsyncProxyController/onEpitaphReceived.md) &#8596; [EpitaphHandler](../package-fidl_fidl/EpitaphHandler.md)

Called when an epitaph is received (from channel closure).   
_read / write_

##### [onResponse](../package-fidl_fidl/AsyncProxyController/onResponse.md) &#8596; [MessageSink](../package-fidl_fidl/MessageSink.md)

Called whenever this object receives a response on a bound channel. [...](../package-fidl_fidl/AsyncProxyController/onResponse.md)  
_read / write_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_

##### [state](../package-fidl_fidl/AsyncProxyController/state.md) &#8596; [InterfaceState](../package-fidl_fidl/InterfaceState-class.md)

Gets the current state.   
_@protected, read / write, inherited_

##### [stateChanges](../package-fidl_fidl/AsyncProxyController/stateChanges.md) &#8594; [Stream](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Stream-class.html)&lt;[InterfaceState](../package-fidl_fidl/InterfaceState-class.md)>

A stream of state changes.   
_read-only, inherited_

##### [whenBound](../package-fidl_fidl/AsyncProxyController/whenBound.md) &#8594; [Future](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Future-class.html)&lt;void>

A future that completes when the interface becomes bound.   
_read-only, inherited_

##### [whenClosed](../package-fidl_fidl/AsyncProxyController/whenClosed.md) &#8594; [Future](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Future-class.html)&lt;void>

A future that completes when the interface is closed.   
_read-only, inherited_


## Methods

##### [bind](../package-fidl_fidl/AsyncProxyController/bind.md)([InterfaceHandle](../package-fidl_fidl/InterfaceHandle-class.md)&lt;T> interfaceHandle) void

Binds the proxy to the given interface handle. [...](../package-fidl_fidl/AsyncProxyController/bind.md)  


##### [close](../package-fidl_fidl/AsyncProxyController/close.md)() void

Close the channel bound to the proxy. [...](../package-fidl_fidl/AsyncProxyController/close.md)  


##### [getCompleter](../package-fidl_fidl/AsyncProxyController/getCompleter.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) txid) [Completer](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Completer-class.html)

Returns the completer associated with the given response message. [...](../package-fidl_fidl/AsyncProxyController/getCompleter.md)  


##### [noSuchMethod](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [proxyError](../package-fidl_fidl/AsyncProxyController/proxyError.md)([FidlError](../package-fidl_fidl/FidlError-class.md) error) void

close the channel and forwards error to any open completers.   


##### [request](../package-fidl_fidl/AsyncProxyController/request.md)() [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md)&lt;T>

Creates an interface request whose peer is bound to this interface proxy. [...](../package-fidl_fidl/AsyncProxyController/request.md)  


##### [sendMessage](../package-fidl_fidl/AsyncProxyController/sendMessage.md)([Message](../package-fidl_fidl/Message-class.md) message) void

Sends the given messages over the bound channel. [...](../package-fidl_fidl/AsyncProxyController/sendMessage.md)  


##### [sendMessageWithResponse](../package-fidl_fidl/AsyncProxyController/sendMessageWithResponse.md)([Message](../package-fidl_fidl/Message-class.md) message, [Completer](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Completer-class.html) completer) void

Sends the given messages over the bound channel and registers a Completer
to handle the response. [...](../package-fidl_fidl/AsyncProxyController/sendMessageWithResponse.md)  


##### [toString](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/toString.html)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_

##### [unbind](../package-fidl_fidl/AsyncProxyController/unbind.md)() [InterfaceHandle](../package-fidl_fidl/InterfaceHandle-class.md)&lt;T>

Unbinds the proxy and returns the unbound channel as an interface handle. [...](../package-fidl_fidl/AsyncProxyController/unbind.md)  



## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_





