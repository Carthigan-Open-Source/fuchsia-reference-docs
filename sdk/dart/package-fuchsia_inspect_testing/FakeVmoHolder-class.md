
# FakeVmoHolder class


<p>A VmoHolder that simply wraps some ByteData.</p>


## Constructors

[FakeVmoHolder](../package-fuchsia_inspect_testing/FakeVmoHolder/FakeVmoHolder.md) ([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) size)

Creates a new <a href="../package-fuchsia_inspect_testing/FakeVmoHolder-class.md">FakeVmoHolder</a> of the given size.   
 

[FakeVmoHolder.fromVmo](../package-fuchsia_inspect_testing/FakeVmoHolder/FakeVmoHolder.fromVmo.md) ([Vmo](../zircon/Vmo-class.md) vmo, {[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) retries: 1024})

Snapshots and loads a real VMO in this holder.   
 _factory_

[FakeVmoHolder.usingData](../package-fuchsia_inspect_testing/FakeVmoHolder/FakeVmoHolder.usingData.md) ([ByteData](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-typed_data/ByteData-class.html) bytes)

Wraps a <a href="../package-fuchsia_inspect_testing/FakeVmoHolder-class.md">FakeVmoHolder</a> around the given data.   
 


## Properties

##### [bytes](../package-fuchsia_inspect_testing/FakeVmoHolder/bytes.md) &#8594; [ByteData](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-typed_data/ByteData-class.html)

The memory contents of this "VMO".   
_final_

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_

##### [size](../package-fuchsia_inspect_testing/FakeVmoHolder/size.md) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Size of the "VMO".   
_final_

##### [vmo](../package-fuchsia_inspect_testing/FakeVmoHolder/vmo.md) &#8594; [Vmo](../zircon/Vmo-class.md)

The raw VMO   
_read-only_


## Methods

##### [beginWork](../package-fuchsia_inspect_testing/FakeVmoHolder/beginWork.md)() void

Starts an update.   


##### [commit](../package-fuchsia_inspect_testing/FakeVmoHolder/commit.md)() void

/ Finishes an update   


##### [noSuchMethod](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [read](../package-fuchsia_inspect_testing/FakeVmoHolder/read.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) size) [ByteData](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-typed_data/ByteData-class.html)

Reads from the "VMO".   


##### [readInt64](../package-fuchsia_inspect_testing/FakeVmoHolder/readInt64.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Reads int64 from VMO.   


##### [toString](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/toString.html)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_

##### [write](../package-fuchsia_inspect_testing/FakeVmoHolder/write.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset, [ByteData](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-typed_data/ByteData-class.html) data) void

Writes to the "VMO".   


##### [writeInt64](../package-fuchsia_inspect_testing/FakeVmoHolder/writeInt64.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) value) void

Writes int64 to VMO.   


##### [writeInt64Direct](../package-fuchsia_inspect_testing/FakeVmoHolder/writeInt64Direct.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) value) void

Writes int64 directly to VMO for immediate visibility.   



## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_





