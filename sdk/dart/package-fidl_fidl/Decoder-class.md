
# Decoder class

    *<Null safety>*



## Constructors

[Decoder](../package-fidl_fidl/Decoder/Decoder.md) ([IncomingMessage](../package-fidl_fidl/IncomingMessage-class.md) message)

   
 

[Decoder.fromRawArgs](../package-fidl_fidl/Decoder/Decoder.fromRawArgs.md) (ByteData data, List&lt;[Handle](../zircon/Handle-class.md)> handles)

   
 


## Properties

##### [data](../package-fidl_fidl/Decoder/data.md) &#8596; ByteData

   
_read / write_

##### [handles](../package-fidl_fidl/Decoder/handles.md) &#8596; List&lt;[Handle](../zircon/Handle-class.md)>

   
_read / write_

##### [hashCode](../package-fidl_fidl/Decoder/hashCode.md) &#8594; int

The hash code for this object. [...](../package-fidl_fidl/Decoder/hashCode.md)  
_read-only, inherited_

##### [nextOutOfLineDepth](../package-fidl_fidl/Decoder/nextOutOfLineDepth.md) &#8594; int

   
_read-only_

##### [runtimeType](../package-fidl_fidl/Decoder/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [claimHandle](../package-fidl_fidl/Decoder/claimHandle.md)() [Handle](../zircon/Handle-class.md)

   


##### [claimMemory](../package-fidl_fidl/Decoder/claimMemory.md)(int size) int

   


##### [claimMemoryComplete](../package-fidl_fidl/Decoder/claimMemoryComplete.md)() void

This method should be invoked as soon as the out-of-line object defined by
a call to the claimMemory() method has been fully read.   


##### [countClaimedHandles](../package-fidl_fidl/Decoder/countClaimedHandles.md)() int

   


##### [countUnclaimedHandles](../package-fidl_fidl/Decoder/countUnclaimedHandles.md)() int

   


##### [decodeBool](../package-fidl_fidl/Decoder/decodeBool.md)(int offset) bool

   


##### [decodeFloat32](../package-fidl_fidl/Decoder/decodeFloat32.md)(int offset) double

   


##### [decodeFloat64](../package-fidl_fidl/Decoder/decodeFloat64.md)(int offset) double

   


##### [decodeInt8](../package-fidl_fidl/Decoder/decodeInt8.md)(int offset) int

   


##### [decodeInt16](../package-fidl_fidl/Decoder/decodeInt16.md)(int offset) int

   


##### [decodeInt32](../package-fidl_fidl/Decoder/decodeInt32.md)(int offset) int

   


##### [decodeInt64](../package-fidl_fidl/Decoder/decodeInt64.md)(int offset) int

   


##### [decodeUint8](../package-fidl_fidl/Decoder/decodeUint8.md)(int offset) int

   


##### [decodeUint16](../package-fidl_fidl/Decoder/decodeUint16.md)(int offset) int

   


##### [decodeUint32](../package-fidl_fidl/Decoder/decodeUint32.md)(int offset) int

   


##### [decodeUint64](../package-fidl_fidl/Decoder/decodeUint64.md)(int offset) int

   


##### [nextOffset](../package-fidl_fidl/Decoder/nextOffset.md)() int

   


##### [noSuchMethod](../package-fidl_fidl/Decoder/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-fidl_fidl/Decoder/noSuchMethod.md)  
_inherited_

##### [toString](../package-fidl_fidl/Decoder/toString.md)() String

Returns a string representation of this object.   
_inherited_


## Operators

##### [operator ==](../package-fidl_fidl/Decoder/operator_equals.md)(Object other) bool

The equality operator. [...](../package-fidl_fidl/Decoder/operator_equals.md)  
_inherited_





