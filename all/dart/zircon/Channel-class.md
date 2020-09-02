
# Channel class


<p>Typed wrapper around a Zircon channel object.</p>


## Constructors

[Channel](../zircon/Channel/Channel.md) ([Handle](../zircon/Handle-class.md) handle)

   
 

[Channel.fromFile](../zircon/Channel/Channel.fromFile.md) ([String](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/String-class.html) path)

Gets a Channel for accessing the file at <code>path</code>. [...](../zircon/Channel/Channel.fromFile.md)  
 _factory_


## Properties

##### [handle](../zircon/Channel/handle.md) &#8594; [Handle](../zircon/Handle-class.md)

   
_read-only, inherited_

##### [hashCode](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [isValid](../zircon/Channel/isValid.md) &#8594; [bool](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/bool-class.html)

   
_read-only, inherited_

##### [runtimeType](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [close](../zircon/Channel/close.md)() void

   
_inherited_

##### [noSuchMethod](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [passHandle](../zircon/Channel/passHandle.md)() [Handle](../zircon/Handle-class.md)

   
_inherited_

##### [queryAndRead](../zircon/Channel/queryAndRead.md)() [ReadResult](../zircon/ReadResult-class.md)

   


##### [toString](../zircon/Channel/toString.md)() [String](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_

##### [write](../zircon/Channel/write.md)([ByteData](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-typed_data/ByteData-class.html) data, [[List](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/List-class.html)&lt;[Handle](../zircon/Handle-class.md)> handles]) [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html)

   



## Operators

##### [operator ==](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/operator_equals.html)  
_inherited_




## Constants

##### [MAX_MSG_BYTES](../zircon/Channel/MAX_MSG_BYTES-constant.md) const [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html)

   


##### [MAX_MSG_HANDLES](../zircon/Channel/MAX_MSG_HANDLES-constant.md) const [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html)

   


##### [PEER_CLOSED](../zircon/Channel/PEER_CLOSED-constant.md) const [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html)

   


##### [READ_MAY_DISCARD](../zircon/Channel/READ_MAY_DISCARD-constant.md) const [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html)

   


##### [READABLE](../zircon/Channel/READABLE-constant.md) const [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html)

   


##### [WRITABLE](../zircon/Channel/WRITABLE-constant.md) const [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html)

   



