


# SimpleFidlType&lt;T> class











**Inheritance**

- Object
- [FidlType](../package-fidl_fidl/FidlType-class.md)&lt;T, List&lt;T>>
- SimpleFidlType



**Implementers**

- [ArrayType](../package-fidl_fidl/ArrayType-class.md)
- [BitsType](../package-fidl_fidl/BitsType-class.md)
- [BoolType](../package-fidl_fidl/BoolType-class.md)
- [ChannelType](../package-fidl_fidl/ChannelType-class.md)
- [EnumType](../package-fidl_fidl/EnumType-class.md)
- [EventPairType](../package-fidl_fidl/EventPairType-class.md)
- [HandleType](../package-fidl_fidl/HandleType-class.md)
- [InterfaceHandleType](../package-fidl_fidl/InterfaceHandleType-class.md)
- [InterfaceRequestType](../package-fidl_fidl/InterfaceRequestType-class.md)
- [NullableHandleType](../package-fidl_fidl/NullableHandleType-class.md)
- [NullableInterfaceHandleType](../package-fidl_fidl/NullableInterfaceHandleType-class.md)
- [NullableInterfaceRequestType](../package-fidl_fidl/NullableInterfaceRequestType-class.md)
- [NullableStringType](../package-fidl_fidl/NullableStringType-class.md)
- [NullableUnionType](../package-fidl_fidl/NullableUnionType-class.md)
- [NullableVectorType](../package-fidl_fidl/NullableVectorType-class.md)
- [PointerType](../package-fidl_fidl/PointerType-class.md)
- [SocketType](../package-fidl_fidl/SocketType-class.md)
- [StringType](../package-fidl_fidl/StringType-class.md)
- [StructType](../package-fidl_fidl/StructType-class.md)
- [TableType](../package-fidl_fidl/TableType-class.md)
- [UnionType](../package-fidl_fidl/UnionType-class.md)
- [UnknownRawDataType](../package-fidl_fidl/UnknownRawDataType-class.md)
- [VectorType](../package-fidl_fidl/VectorType-class.md)
- [VmoType](../package-fidl_fidl/VmoType-class.md)



## Constructors

[SimpleFidlType](../package-fidl_fidl/SimpleFidlType/SimpleFidlType.md) ({required int inlineSizeV1, required int inlineSizeV2})

   _const_ 


## Properties

##### [hashCode](../package-fidl_fidl/FidlType/hashCode.md) &#8594; int



The hash code for this object. [...](../package-fidl_fidl/FidlType/hashCode.md)  
_read-only, inherited_



##### [inlineSizeV1](../package-fidl_fidl/FidlType/inlineSizeV1.md) &#8594; int



   
_final, inherited_



##### [inlineSizeV2](../package-fidl_fidl/FidlType/inlineSizeV2.md) &#8594; int



   
_final, inherited_



##### [runtimeType](../package-fidl_fidl/FidlType/runtimeType.md) &#8594; Type



A representation of the runtime type of the object.   
_read-only, inherited_




## Methods

##### [decode](../package-fidl_fidl/FidlType/decode.md)([Decoder](../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth) T



   
_inherited_



##### [decodeArray](../package-fidl_fidl/SimpleFidlType/decodeArray.md)([Decoder](../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset, int depth) List&lt;T>



   
_override_



##### [decodeObject](../package-fidl_fidl/FidlType/decodeObject.md)([Decoder](../package-fidl_fidl/Decoder-class.md) decoder, int offset, int inlineSize, int depth) T



   
_inherited_



##### [encode](../package-fidl_fidl/FidlType/encode.md)([Encoder](../package-fidl_fidl/Encoder-class.md) encoder, T value, int offset, int depth) void



   
_inherited_



##### [encodeArray](../package-fidl_fidl/FidlType/encodeArray.md)([Encoder](../package-fidl_fidl/Encoder-class.md) encoder, Iterable&lt;T> value, int offset, int depth) void



   
_inherited_



##### [inlineSize](../package-fidl_fidl/FidlType/inlineSize.md)([WireFormat](../package-fidl_fidl/WireFormat.md) wireFormat) int



   
_inherited_



##### [noSuchMethod](../package-fidl_fidl/FidlType/noSuchMethod.md)(Invocation invocation) dynamic



Invoked when a non-existent method or property is accessed. [...](../package-fidl_fidl/FidlType/noSuchMethod.md)  
_inherited_



##### [toString](../package-fidl_fidl/FidlType/toString.md)() String



A string representation of this object. [...](../package-fidl_fidl/FidlType/toString.md)  
_inherited_




## Operators

##### [operator ==](../package-fidl_fidl/FidlType/operator_equals.md)(Object other) bool



The equality operator. [...](../package-fidl_fidl/FidlType/operator_equals.md)  
_inherited_











