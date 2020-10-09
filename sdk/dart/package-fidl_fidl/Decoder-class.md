
# Decoder class




## Constructors

[Decoder](../package-fidl_fidl/Decoder/Decoder.md) ([Message](../package-fidl_fidl/Message-class.md) message)

   
 

[Decoder.fromRawArgs](../package-fidl_fidl/Decoder/Decoder.fromRawArgs.md) ([ByteData](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-typed_data/ByteData-class.html) data, [List](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/List-class.html)&lt;[Handle](../zircon/Handle-class.md)> handles)

   
 


## Properties

##### [data](../package-fidl_fidl/Decoder/data.md) &#8596; [ByteData](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-typed_data/ByteData-class.html)

   
_read / write_

##### [handles](../package-fidl_fidl/Decoder/handles.md) &#8596; [List](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/List-class.html)&lt;[Handle](../zircon/Handle-class.md)>

   
_read / write_

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [claimHandle](../package-fidl_fidl/Decoder/claimHandle.md)() [Handle](../zircon/Handle-class.md)

   


##### [claimMemory](../package-fidl_fidl/Decoder/claimMemory.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) size) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

   


##### [countClaimedHandles](../package-fidl_fidl/Decoder/countClaimedHandles.md)() [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

   


##### [decodeBool](../package-fidl_fidl/Decoder/decodeBool.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

   


##### [decodeFloat32](../package-fidl_fidl/Decoder/decodeFloat32.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset) [double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html)

   


##### [decodeFloat64](../package-fidl_fidl/Decoder/decodeFloat64.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset) [double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html)

   


##### [decodeInt8](../package-fidl_fidl/Decoder/decodeInt8.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

   


##### [decodeInt16](../package-fidl_fidl/Decoder/decodeInt16.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

   


##### [decodeInt32](../package-fidl_fidl/Decoder/decodeInt32.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

   


##### [decodeInt64](../package-fidl_fidl/Decoder/decodeInt64.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

   


##### [decodeUint8](../package-fidl_fidl/Decoder/decodeUint8.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

   


##### [decodeUint16](../package-fidl_fidl/Decoder/decodeUint16.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

   


##### [decodeUint32](../package-fidl_fidl/Decoder/decodeUint32.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

   


##### [decodeUint64](../package-fidl_fidl/Decoder/decodeUint64.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

   


##### [nextOffset](../package-fidl_fidl/Decoder/nextOffset.md)() [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

   


##### [noSuchMethod](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [toString](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/toString.html)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_


## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_





