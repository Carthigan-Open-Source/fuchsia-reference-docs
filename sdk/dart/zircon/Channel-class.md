


# Channel class









<p>Typed wrapper around a Zircon channel object.</p>



## Constructors

[Channel](../zircon/Channel/Channel.md) ([Handle](../zircon/Handle-class.md) handle)

    

[Channel.fromFile](../zircon/Channel/Channel.fromFile.md) (String path)

Gets a Channel for accessing the file at <code>path</code>. [...](../zircon/Channel/Channel.fromFile.md)   _factory_


## Properties

##### [handle](../zircon/Channel/handle.md) &#8594; [Handle](../zircon/Handle-class.md)



   
_read-only, inherited_



##### [hashCode](../zircon/Channel/hashCode.md) &#8594; int



The hash code for this object. [...](../zircon/Channel/hashCode.md)  
_read-only, inherited_



##### [isValid](../zircon/Channel/isValid.md) &#8594; bool



   
_read-only, inherited_



##### [runtimeType](../zircon/Channel/runtimeType.md) &#8594; Type



A representation of the runtime type of the object.   
_read-only, inherited_




## Methods

##### [close](../zircon/Channel/close.md)() void



   
_inherited_



##### [noSuchMethod](../zircon/Channel/noSuchMethod.md)(Invocation invocation) dynamic



Invoked when a non-existent method or property is accessed. [...](../zircon/Channel/noSuchMethod.md)  
_inherited_



##### [passHandle](../zircon/Channel/passHandle.md)() [Handle](../zircon/Handle-class.md)



   
_inherited_



##### [queryAndRead](../zircon/Channel/queryAndRead.md)() [ReadResult](../zircon/ReadResult-class.md)



   




##### [queryAndReadEtc](../zircon/Channel/queryAndReadEtc.md)() [ReadEtcResult](../zircon/ReadEtcResult-class.md)



   




##### [toString](../zircon/Channel/toString.md)() String



A string representation of this object. [...](../zircon/Channel/toString.md)  
_inherited_



##### [write](../zircon/Channel/write.md)(ByteData data, [List&lt;[Handle](../zircon/Handle-class.md)> handles]) int



   




##### [writeEtc](../zircon/Channel/writeEtc.md)(ByteData data, [List&lt;[HandleDisposition](../zircon/HandleDisposition-class.md)> handleDispositions]) int



   





## Operators

##### [operator ==](../zircon/Channel/operator_equals.md)(Object other) bool



The equality operator. [...](../zircon/Channel/operator_equals.md)  
_inherited_






## Constants

##### [MAX_MSG_BYTES](../zircon/Channel/MAX_MSG_BYTES-constant.md) const int



   




##### [MAX_MSG_HANDLES](../zircon/Channel/MAX_MSG_HANDLES-constant.md) const int



   




##### [PEER_CLOSED](../zircon/Channel/PEER_CLOSED-constant.md) const int



   




##### [READ_MAY_DISCARD](../zircon/Channel/READ_MAY_DISCARD-constant.md) const int



   




##### [READABLE](../zircon/Channel/READABLE-constant.md) const int



   




##### [WRITABLE](../zircon/Channel/WRITABLE-constant.md) const int



   









