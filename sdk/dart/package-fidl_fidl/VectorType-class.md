
# VectorType&lt;T extends List> class

    *<Null safety>*


**Inheritance**

- Object
- [FidlType](../package-fidl_fidl/FidlType-class.md)&lt;T>
- [NullableFidlType](../package-fidl_fidl/NullableFidlType-class.md)&lt;T>
- VectorType






## Constructors

[VectorType](../package-fidl_fidl/VectorType/VectorType.md) ({[FidlType](../package-fidl_fidl/FidlType-class.md) element, int maybeElementCount, bool nullable})

   
_const_ 


## Properties

##### [element](../package-fidl_fidl/VectorType/element.md) &#8594; [FidlType](../package-fidl_fidl/FidlType-class.md)

   
_final_

##### [hashCode](../package-fidl_fidl/FidlType/hashCode.md) &#8594; int

The hash code for this object. [...](../package-fidl_fidl/FidlType/hashCode.md)  
_read-only, inherited_

##### [inlineSize](../package-fidl_fidl/FidlType/inlineSize.md) &#8594; int

   
_final, inherited_

##### [maybeElementCount](../package-fidl_fidl/VectorType/maybeElementCount.md) &#8594; int

   
_final_

##### [nullable](../package-fidl_fidl/NullableFidlType/nullable.md) &#8594; bool

   
_final, inherited_

##### [runtimeType](../package-fidl_fidl/FidlType/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [decode](../package-fidl_fidl/VectorType/decode.md)([Decoder](../package-fidl_fidl/Decoder-class.md) decoder, int offset) T

   
_override_

##### [decodeArray](../package-fidl_fidl/FidlType/decodeArray.md)([Decoder](../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset) List&lt;T>

   
_inherited_

##### [decodingInlineSize](../package-fidl_fidl/FidlType/decodingInlineSize.md)([Decoder](../package-fidl_fidl/Decoder-class.md) decoder) int

   
_inherited_

##### [encode](../package-fidl_fidl/VectorType/encode.md)([Encoder](../package-fidl_fidl/Encoder-class.md) encoder, T value, int offset) void

   
_override_

##### [encodeArray](../package-fidl_fidl/FidlType/encodeArray.md)([Encoder](../package-fidl_fidl/Encoder-class.md) encoder, List&lt;T> value, int offset) void

   
_inherited_

##### [encodingInlineSize](../package-fidl_fidl/FidlType/encodingInlineSize.md)([Encoder](../package-fidl_fidl/Encoder-class.md) encoder) int

   
_inherited_

##### [noSuchMethod](../package-fidl_fidl/FidlType/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-fidl_fidl/FidlType/noSuchMethod.md)  
_inherited_

##### [toString](../package-fidl_fidl/FidlType/toString.md)() String

Returns a string representation of this object.   
_inherited_

##### [validate](../package-fidl_fidl/VectorType/validate.md)(T value) void

   


##### [validateEncoded](../package-fidl_fidl/VectorType/validateEncoded.md)(int count, int data) void

   



## Operators

##### [operator ==](../package-fidl_fidl/FidlType/operator_equals.md)(Object other) bool

The equality operator. [...](../package-fidl_fidl/FidlType/operator_equals.md)  
_inherited_





