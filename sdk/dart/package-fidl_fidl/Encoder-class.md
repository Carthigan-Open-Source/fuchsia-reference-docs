
# Encoder class

    *<Null safety>*



## Constructors

[Encoder](../package-fidl_fidl/Encoder/Encoder.md) ()

   
 


## Properties

##### [data](../package-fidl_fidl/Encoder/data.md) &#8596; ByteData

   
_read / write_

##### [hashCode](../package-fidl_fidl/Encoder/hashCode.md) &#8594; int

The hash code for this object. [...](../package-fidl_fidl/Encoder/hashCode.md)  
_read-only, inherited_

##### [message](../package-fidl_fidl/Encoder/message.md) &#8594; [OutgoingMessage](../package-fidl_fidl/OutgoingMessage-class.md)

   
_read-only_

##### [nextOutOfLineDepth](../package-fidl_fidl/Encoder/nextOutOfLineDepth.md) &#8594; int

   
_read-only_

##### [runtimeType](../package-fidl_fidl/Encoder/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [addHandle](../package-fidl_fidl/Encoder/addHandle.md)([Handle](../zircon/Handle-class.md) value) void

   


##### [alloc](../package-fidl_fidl/Encoder/alloc.md)(int size) int

   


##### [allocComplete](../package-fidl_fidl/Encoder/allocComplete.md)() void

This method should be invoked as soon as the out-of-line object created by
a call to the alloc() method has been fully written.   


##### [countHandles](../package-fidl_fidl/Encoder/countHandles.md)() int

   


##### [encodeBool](../package-fidl_fidl/Encoder/encodeBool.md)(bool value, int offset) void

   


##### [encodeFloat32](../package-fidl_fidl/Encoder/encodeFloat32.md)(double value, int offset) void

   


##### [encodeFloat64](../package-fidl_fidl/Encoder/encodeFloat64.md)(double value, int offset) void

   


##### [encodeInt8](../package-fidl_fidl/Encoder/encodeInt8.md)(int value, int offset) void

   


##### [encodeInt16](../package-fidl_fidl/Encoder/encodeInt16.md)(int value, int offset) void

   


##### [encodeInt32](../package-fidl_fidl/Encoder/encodeInt32.md)(int value, int offset) void

   


##### [encodeInt64](../package-fidl_fidl/Encoder/encodeInt64.md)(int value, int offset) void

   


##### [encodeMessageHeader](../package-fidl_fidl/Encoder/encodeMessageHeader.md)(int ordinal, int txid) void

   


##### [encodeUint8](../package-fidl_fidl/Encoder/encodeUint8.md)(int value, int offset) void

   


##### [encodeUint16](../package-fidl_fidl/Encoder/encodeUint16.md)(int value, int offset) void

   


##### [encodeUint32](../package-fidl_fidl/Encoder/encodeUint32.md)(int value, int offset) void

   


##### [encodeUint64](../package-fidl_fidl/Encoder/encodeUint64.md)(int value, int offset) void

   


##### [nextOffset](../package-fidl_fidl/Encoder/nextOffset.md)() int

   


##### [noSuchMethod](../package-fidl_fidl/Encoder/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-fidl_fidl/Encoder/noSuchMethod.md)  
_inherited_

##### [toString](../package-fidl_fidl/Encoder/toString.md)() String

Returns a string representation of this object.   
_inherited_


## Operators

##### [operator ==](../package-fidl_fidl/Encoder/operator_equals.md)(Object other) bool

The equality operator. [...](../package-fidl_fidl/Encoder/operator_equals.md)  
_inherited_





