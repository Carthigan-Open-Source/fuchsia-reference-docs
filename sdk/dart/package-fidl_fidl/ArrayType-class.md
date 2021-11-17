


# ArrayType&lt;T, I extends Iterable&lt;T>> class











**Inheritance**

- Object
- [FidlType](../package-fidl_fidl/FidlType-class.md)&lt;I, List&lt;I>>
- [SimpleFidlType](../package-fidl_fidl/SimpleFidlType-class.md)&lt;I>
- ArrayType






## Constructors

[ArrayType](../package-fidl_fidl/ArrayType/ArrayType.md) ({dynamic element, dynamic elementCount})

   _const_ 


## Properties

##### [element](../package-fidl_fidl/ArrayType/element.md) &#8594; [FidlType](../package-fidl_fidl/FidlType-class.md)&lt;T, I>



   
_final_



##### [elementCount](../package-fidl_fidl/ArrayType/elementCount.md) &#8594; int



   
_final_



##### [hashCode](../package-fidl_fidl/FidlType/hashCode.md) &#8594; int



The hash code for this object. [...](../package-fidl_fidl/FidlType/hashCode.md)  
_read-only, inherited_



##### [inlineSizeV1](../package-fidl_fidl/ArrayType/inlineSizeV1.md) &#8594; int



   
_read-only, override_



##### [inlineSizeV2](../package-fidl_fidl/ArrayType/inlineSizeV2.md) &#8594; int



   
_read-only, override_



##### [runtimeType](../package-fidl_fidl/FidlType/runtimeType.md) &#8594; Type



A representation of the runtime type of the object.   
_read-only, inherited_




## Methods

##### [decode](../package-fidl_fidl/ArrayType/decode.md)([Decoder](../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth) I



   
_override_



##### [decodeArray](../package-fidl_fidl/SimpleFidlType/decodeArray.md)([Decoder](../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset, int depth) List&lt;I>



   
_inherited_



##### [decodeObject](../package-fidl_fidl/FidlType/decodeObject.md)([Decoder](../package-fidl_fidl/Decoder-class.md) decoder, int offset, int inlineSize, int depth) I



   
_inherited_



##### [encode](../package-fidl_fidl/ArrayType/encode.md)([Encoder](../package-fidl_fidl/Encoder-class.md) encoder, Iterable&lt;T> value, int offset, int depth) void



   
_override_



##### [encodeArray](../package-fidl_fidl/FidlType/encodeArray.md)([Encoder](../package-fidl_fidl/Encoder-class.md) encoder, Iterable&lt;I> value, int offset, int depth) void



   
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











