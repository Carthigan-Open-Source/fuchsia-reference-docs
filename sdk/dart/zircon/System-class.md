
# System class





## Properties

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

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



## Static Methods

##### [channelCreate](../zircon/System/channelCreate.md)([[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) options = 0]) [HandlePairResult](../zircon/HandlePairResult-class.md)

   


##### [channelFromFile](../zircon/System/channelFromFile.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) path) [HandleResult](../zircon/HandleResult-class.md)

   


##### [channelQueryAndRead](../zircon/System/channelQueryAndRead.md)([Handle](../zircon/Handle-class.md) channel) [ReadResult](../zircon/ReadResult-class.md)

   


##### [channelWrite](../zircon/System/channelWrite.md)([Handle](../zircon/Handle-class.md) channel, [ByteData](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-typed_data/ByteData-class.html) data, [List](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/List-class.html)&lt;[Handle](../zircon/Handle-class.md)> handles) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

   


##### [clockGet](../zircon/System/clockGet.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) clockId) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

   


##### [connectToService](../zircon/System/connectToService.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) path, [Handle](../zircon/Handle-class.md) channel) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

   


##### [eventpairCreate](../zircon/System/eventpairCreate.md)([[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) options = 0]) [HandlePairResult](../zircon/HandlePairResult-class.md)

   


##### [socketCreate](../zircon/System/socketCreate.md)([[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) options = 0]) [HandlePairResult](../zircon/HandlePairResult-class.md)

   


##### [socketRead](../zircon/System/socketRead.md)([Handle](../zircon/Handle-class.md) socket, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) size) [ReadResult](../zircon/ReadResult-class.md)

   


##### [socketWrite](../zircon/System/socketWrite.md)([Handle](../zircon/Handle-class.md) socket, [ByteData](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-typed_data/ByteData-class.html) data, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) options) [WriteResult](../zircon/WriteResult-class.md)

   


##### [vmoCreate](../zircon/System/vmoCreate.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) size, [[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) options = 0]) [HandleResult](../zircon/HandleResult-class.md)

   


##### [vmoFromFile](../zircon/System/vmoFromFile.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) path) [FromFileResult](../zircon/FromFileResult-class.md)

   


##### [vmoGetSize](../zircon/System/vmoGetSize.md)([Handle](../zircon/Handle-class.md) vmo) [GetSizeResult](../zircon/GetSizeResult-class.md)

   


##### [vmoMap](../zircon/System/vmoMap.md)([Handle](../zircon/Handle-class.md) vmo) [MapResult](../zircon/MapResult-class.md)

   


##### [vmoRead](../zircon/System/vmoRead.md)([Handle](../zircon/Handle-class.md) vmo, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) size) [ReadResult](../zircon/ReadResult-class.md)

   


##### [vmoSetSize](../zircon/System/vmoSetSize.md)([Handle](../zircon/Handle-class.md) vmo, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) size) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

   


##### [vmoWrite](../zircon/System/vmoWrite.md)([Handle](../zircon/Handle-class.md) vmo, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset, [ByteData](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-typed_data/ByteData-class.html) bytes) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

   




