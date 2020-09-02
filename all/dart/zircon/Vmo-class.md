
# Vmo class


<p>Typed wrapper around a Zircon vmo object.</p>




**Implementers**

- [SizedVmo](../zircon/SizedVmo-class.md)



## Constructors

[Vmo](../zircon/Vmo/Vmo.md) ([Handle](../zircon/Handle-class.md) handle)

   
 


## Properties

##### [handle](../zircon/Vmo/handle.md) &#8594; [Handle](../zircon/Handle-class.md)

   
_read-only, inherited_

##### [hashCode](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [isValid](../zircon/Vmo/isValid.md) &#8594; [bool](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/bool-class.html)

   
_read-only, inherited_

##### [runtimeType](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [close](../zircon/Vmo/close.md)() void

   
_inherited_

##### [duplicate](../zircon/Vmo/duplicate.md)([int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) rights) [Vmo](../zircon/Vmo-class.md)

Duplicate this <a href="../zircon/Vmo-class.md">Vmo</a> with the given rights.   


##### [getSize](../zircon/Vmo/getSize.md)() [GetSizeResult](../zircon/GetSizeResult-class.md)

   


##### [map](../zircon/Vmo/map.md)() [Uint8List](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-typed_data/Uint8List-class.html)

Maps the Vmo into the process's root vmar, and returns it as a typed data
array. [...](../zircon/Vmo/map.md)  


##### [noSuchMethod](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [passHandle](../zircon/Vmo/passHandle.md)() [Handle](../zircon/Handle-class.md)

   
_inherited_

##### [read](../zircon/Vmo/read.md)([int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) numBytes, [[int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) vmoOffset = 0]) [ReadResult](../zircon/ReadResult-class.md)

   


##### [setSize](../zircon/Vmo/setSize.md)([int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) size) [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html)

   


##### [toString](../zircon/Vmo/toString.md)() [String](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_

##### [write](../zircon/Vmo/write.md)([ByteData](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-typed_data/ByteData-class.html) data, [[int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) vmoOffset = 0]) [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html)

   



## Operators

##### [operator ==](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/operator_equals.html)  
_inherited_





