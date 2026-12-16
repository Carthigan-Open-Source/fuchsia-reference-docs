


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
- [TransportErrType](../package-fidl_fidl/TransportErrType-class.md)
- [UnionType](../package-fidl_fidl/UnionType-class.md)
- [UnknownRawDataType](../package-fidl_fidl/UnknownRawDataType-class.md)
- [VectorType](../package-fidl_fidl/VectorType-class.md)
- [VmoType](../package-fidl_fidl/VmoType-class.md)





## Constructors

[SimpleFidlType](../package-fidl_fidl/SimpleFidlType/SimpleFidlType.md) ({int inlineSize})

  _const_ 


## Properties

##### [hashCode](../package-fidl_fidl/FidlType/hashCode.md) &#8594; int



The hash code for this object.  
_<span class="feature read-only">read-only</span><span class="feature inherited">inherited</span>_



##### [inlineSize](../package-fidl_fidl/FidlType/inlineSize.md) &#8594; int



  
_<span class="feature final">final</span><span class="feature inherited">inherited</span>_



##### [runtimeType](../package-fidl_fidl/FidlType/runtimeType.md) &#8594; Type



A representation of the runtime type of the object.  
_<span class="feature read-only">read-only</span><span class="feature inherited">inherited</span>_





## Methods

##### [decode](../package-fidl_fidl/FidlType/decode.md)([Decoder](../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth) T



  
_<span class="feature inherited">inherited</span>_



##### [decodeArray](../package-fidl_fidl/SimpleFidlType/decodeArray.md)([Decoder](../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset, int depth) List&lt;T>



  
_<span class="feature override">override</span>_



##### [decodeObject](../package-fidl_fidl/FidlType/decodeObject.md)([Decoder](../package-fidl_fidl/Decoder-class.md) decoder, int offset, int inlineSize, int depth) T



  
_<span class="feature inherited">inherited</span>_



##### [encode](../package-fidl_fidl/FidlType/encode.md)([Encoder](../package-fidl_fidl/Encoder-class.md) encoder, T value, int offset, int depth) void



  
_<span class="feature inherited">inherited</span>_



##### [encodeArray](../package-fidl_fidl/FidlType/encodeArray.md)([Encoder](../package-fidl_fidl/Encoder-class.md) encoder, Iterable&lt;T> value, int offset, int depth) void



  
_<span class="feature inherited">inherited</span>_



##### [noSuchMethod](../package-fidl_fidl/FidlType/noSuchMethod.md)(Invocation invocation) dynamic



Invoked when a non-existent method or property is accessed.  
_<span class="feature inherited">inherited</span>_



##### [toString](../package-fidl_fidl/FidlType/toString.md)() String



A string representation of this object.  
_<span class="feature inherited">inherited</span>_





## Operators

##### [operator ==](../package-fidl_fidl/FidlType/operator_equals.md)(Object other) bool



The equality operator.  
_<span class="feature inherited">inherited</span>_















