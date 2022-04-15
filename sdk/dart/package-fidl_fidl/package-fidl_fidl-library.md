


# fidl library









<p>The FIDL Dart package which provides mechanisms for interacting with the
FIDL IPC system. This package is a dependency of any Proxy or Binding
classes implemented by generated FIDL code. It is often used directly in
author code to retrieve type definitions (e.g. InterfaceHandle,
InterfaceRequest, etc.) for interacting with certain FIDL services.</p>


## Classes

##### [ArrayType](../package-fidl_fidl/ArrayType-class.md)&lt;T, I extends Iterable&lt;T>>



 


##### [AsyncBinding](../package-fidl_fidl/AsyncBinding-class.md)&lt;T>



Listens for messages and dispatches them to an implementation of <code>T</code>. 


##### [AsyncProxy](../package-fidl_fidl/AsyncProxy-class.md)&lt;T>



Sends messages to a remote implementation of <code>T</code> 


##### [AsyncProxyController](../package-fidl_fidl/AsyncProxyController-class.md)&lt;T>



A controller for Future based proxies. 


##### [Binding](../package-fidl_fidl/Binding-class.md)&lt;T>



Listens for messages and dispatches them to an implementation of T. 


##### [Bits](../package-fidl_fidl/Bits-class.md)



 


##### [BitsType](../package-fidl_fidl/BitsType-class.md)&lt;T extends [Bits](../package-fidl_fidl/Bits-class.md)>



 


##### [BoolType](../package-fidl_fidl/BoolType-class.md)



 


##### [ChannelType](../package-fidl_fidl/ChannelType-class.md)



 


##### [Decoder](../package-fidl_fidl/Decoder-class.md)



 


##### [Encoder](../package-fidl_fidl/Encoder-class.md)



 


##### [Enum](../package-fidl_fidl/Enum-class.md)



 


##### [EnumType](../package-fidl_fidl/EnumType-class.md)&lt;T extends [Enum](../package-fidl_fidl/Enum-class.md)>



 


##### [EnvelopeHeader](../package-fidl_fidl/EnvelopeHeader-class.md)



 


##### [EventPairType](../package-fidl_fidl/EventPairType-class.md)



 


##### [FidlType](../package-fidl_fidl/FidlType-class.md)&lt;T, I extends Iterable&lt;T>>



 


##### [Float32Type](../package-fidl_fidl/Float32Type-class.md)



 


##### [Float64Type](../package-fidl_fidl/Float64Type-class.md)



 


##### [HandleType](../package-fidl_fidl/HandleType-class.md)



 


##### [IncomingMessage](../package-fidl_fidl/IncomingMessage-class.md)



 


##### [Int8Type](../package-fidl_fidl/Int8Type-class.md)



 


##### [Int16Type](../package-fidl_fidl/Int16Type-class.md)



 


##### [Int32Type](../package-fidl_fidl/Int32Type-class.md)



 


##### [Int64Type](../package-fidl_fidl/Int64Type-class.md)



 


##### [InterfaceHandle](../package-fidl_fidl/InterfaceHandle-class.md)&lt;T>



A channel over which messages from interface T can be sent. [...](../package-fidl_fidl/InterfaceHandle-class.md)


##### [InterfaceHandleType](../package-fidl_fidl/InterfaceHandleType-class.md)&lt;T>



 


##### [InterfacePair](../package-fidl_fidl/InterfacePair-class.md)&lt;T>



 


##### [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md)&lt;T>



A channel over which messages from interface T can be received. [...](../package-fidl_fidl/InterfaceRequest-class.md)


##### [InterfaceRequestType](../package-fidl_fidl/InterfaceRequestType-class.md)&lt;T>



 


##### [MemberType](../package-fidl_fidl/MemberType-class.md)&lt;T>



 


##### [MethodType](../package-fidl_fidl/MethodType-class.md)



 


##### [None](../package-fidl_fidl/None-class.md)&lt;T>



<a href="../package-fidl_fidl/None-class.md">None</a> can be assigned to an <a href="../package-fidl_fidl/OptionalNullable-class.md">OptionalNullable</a> to convey that <code>null</code>
should be used instead of a default. 


##### [NullableHandleType](../package-fidl_fidl/NullableHandleType-class.md)&lt;W>



 


##### [NullableInterfaceHandleType](../package-fidl_fidl/NullableInterfaceHandleType-class.md)&lt;T>



 


##### [NullableInterfaceRequestType](../package-fidl_fidl/NullableInterfaceRequestType-class.md)&lt;T>



 


##### [NullableStringType](../package-fidl_fidl/NullableStringType-class.md)



 


##### [NullableUnionType](../package-fidl_fidl/NullableUnionType-class.md)&lt;T extends [Union](../package-fidl_fidl/Union-class.md)>



 


##### [NullableVectorType](../package-fidl_fidl/NullableVectorType-class.md)&lt;T, I extends Iterable&lt;T>>



 


##### [OptionalNullable](../package-fidl_fidl/OptionalNullable-class.md)&lt;T>



A wrapper type for optional values that may also be <code>null</code>. This generic
class can be used in argument lists for optional arguments. When called, the
argument state will be one of: [...](../package-fidl_fidl/OptionalNullable-class.md)


##### [OutgoingMessage](../package-fidl_fidl/OutgoingMessage-class.md)



 


##### [PointerType](../package-fidl_fidl/PointerType-class.md)&lt;T>



 


##### [Proxy](../package-fidl_fidl/Proxy-class.md)&lt;T>



Sends messages to a remote implementation of <code>T</code> 


##### [ProxyController](../package-fidl_fidl/ProxyController-class.md)&lt;T>



The control plane for an interface proxy. [...](../package-fidl_fidl/ProxyController-class.md)


##### [ProxyError](../package-fidl_fidl/ProxyError-class.md)



The object that <a href="../package-fidl_fidl/ProxyController/error.md">ProxyController&lt;T&gt;.error</a> completes with when there is
an error. 


##### [Service](../package-fidl_fidl/Service-class.md)



Representation of a service that all <code>T</code> implementations should extend from. 


##### [ServiceData](../package-fidl_fidl/ServiceData-class.md)&lt;T>



Exposes the ability to get a hold of the service runtime name and bindings. 


##### [SimpleFidlType](../package-fidl_fidl/SimpleFidlType-class.md)&lt;T>



 


##### [SocketType](../package-fidl_fidl/SocketType-class.md)



 


##### [Some](../package-fidl_fidl/Some-class.md)&lt;T>



A value wrapped in <a href="../package-fidl_fidl/Some-class.md">Some</a> can be assigned to an <a href="../package-fidl_fidl/OptionalNullable-class.md">OptionalNullable</a> to
convey the value should be used instead of a default. 


##### [StatusType](../package-fidl_fidl/StatusType-class.md)



 


##### [StringType](../package-fidl_fidl/StringType-class.md)



 


##### [Struct](../package-fidl_fidl/Struct-class.md)



 


##### [StructType](../package-fidl_fidl/StructType-class.md)&lt;T extends [Struct](../package-fidl_fidl/Struct-class.md)>



 


##### [Table](../package-fidl_fidl/Table-class.md)



 


##### [TableType](../package-fidl_fidl/TableType-class.md)&lt;T extends [Table](../package-fidl_fidl/Table-class.md)>



 


##### [Uint8Type](../package-fidl_fidl/Uint8Type-class.md)



 


##### [Uint16Type](../package-fidl_fidl/Uint16Type-class.md)



 


##### [Uint32Type](../package-fidl_fidl/Uint32Type-class.md)



 


##### [Uint64Type](../package-fidl_fidl/Uint64Type-class.md)



 


##### [Union](../package-fidl_fidl/Union-class.md)



 


##### [UnionType](../package-fidl_fidl/UnionType-class.md)&lt;T extends [Union](../package-fidl_fidl/Union-class.md)>



 


##### [UnknownEvent](../package-fidl_fidl/UnknownEvent-class.md)



Event used when an unknown, flexible event is received. 


##### [UnknownRawData](../package-fidl_fidl/UnknownRawData-class.md)



UnknownRawData is a container for the raw bytes and handles of an unknown
envelope. It has an associate UnknownRawDataType that allows encoding/
decoding instances of this class. 


##### [UnknownRawDataType](../package-fidl_fidl/UnknownRawDataType-class.md)



This encodes/decodes the UnknowRawData assuming it is in an envelope, i.e.
payload bytes followed directly by handles. 


##### [VectorType](../package-fidl_fidl/VectorType-class.md)&lt;T, I extends Iterable&lt;T>>



 


##### [VmoType](../package-fidl_fidl/VmoType-class.md)



 





## Constants

##### [epitaphOrdinal](../package-fidl_fidl/epitaphOrdinal-constant.md) const int



   




##### [kAllocAbsent](../package-fidl_fidl/kAllocAbsent-constant.md) const int



   




##### [kAllocPresent](../package-fidl_fidl/kAllocPresent-constant.md) const int



   




##### [kEnvelopeInlineMarker](../package-fidl_fidl/kEnvelopeInlineMarker-constant.md) const int



   




##### [kEnvelopeOutOfLineMarker](../package-fidl_fidl/kEnvelopeOutOfLineMarker-constant.md) const int



   




##### [kHandleAbsent](../package-fidl_fidl/kHandleAbsent-constant.md) const int



   




##### [kHandlePresent](../package-fidl_fidl/kHandlePresent-constant.md) const int



   




##### [kInlineEnvelopeContentSize](../package-fidl_fidl/kInlineEnvelopeContentSize-constant.md) const int



   




##### [kMagicNumberInitial](../package-fidl_fidl/kMagicNumberInitial-constant.md) const int



   




##### [kMaxCount](../package-fidl_fidl/kMaxCount-constant.md) const int



   




##### [kMessageDyanmicFlagOffset](../package-fidl_fidl/kMessageDyanmicFlagOffset-constant.md) const int



   




##### [kMessageFlagOffset](../package-fidl_fidl/kMessageFlagOffset-constant.md) const int



   




##### [kMessageHeaderSize](../package-fidl_fidl/kMessageHeaderSize-constant.md) const int



   




##### [kMessageMagicOffset](../package-fidl_fidl/kMessageMagicOffset-constant.md) const int



   




##### [kMessageOrdinalOffset](../package-fidl_fidl/kMessageOrdinalOffset-constant.md) const int



   




##### [kMessageTxidOffset](../package-fidl_fidl/kMessageTxidOffset-constant.md) const int



   




##### [kWireFormatDefault](../package-fidl_fidl/kWireFormatDefault-constant.md) const [WireFormat](../package-fidl_fidl/WireFormat.md)



   




##### [kWireFormatV2FlagMask](../package-fidl_fidl/kWireFormatV2FlagMask-constant.md) const int



   






## Functions

##### [align](../package-fidl_fidl/align.md)(int size) int



   




##### [decodeMessage](../package-fidl_fidl/decodeMessage.md)&lt;T>([IncomingMessage](../package-fidl_fidl/IncomingMessage-class.md) message, int inlineSize, [MemberType](../package-fidl_fidl/MemberType-class.md) typ) T



Decodes a FIDL message that contains a single parameter.   




##### [decodeMessageWithCallback](../package-fidl_fidl/decodeMessageWithCallback.md)&lt;A>([IncomingMessage](../package-fidl_fidl/IncomingMessage-class.md) message, int inlineSize, A f([Decoder](../package-fidl_fidl/Decoder-class.md) decoder)) A



Decodes a FIDL message with multiple parameters.  The callback parameter
provides a decoder that is initialized on the provided Message, which
callers can use to decode specific types.  The return result of the callback
(e.g. the decoded parameters, wrapped in a containing class/struct) is
returned as the result of the function.  This functionality (decoding
multiple parameters) is implemented using a callback because returning a
list would be insufficient: the list would be of type List<fidltype>,
whereas we want to retain concrete types of each decoded parameter.  The
only way to accomplish this in Dart is to pass in a function that collects
these multiple values into a bespoke, properly typed class.</fidltype>   




##### [encodeMessage](../package-fidl_fidl/encodeMessage.md)&lt;T>([Encoder](../package-fidl_fidl/Encoder-class.md) encoder, int inlineSize, [MemberType](../package-fidl_fidl/MemberType-class.md) typ, T value) void



Encodes a FIDL message that contains a single parameter.   




##### [encodeMessageWithCallback](../package-fidl_fidl/encodeMessageWithCallback.md)([Encoder](../package-fidl_fidl/Encoder-class.md) encoder, int inlineSize, dynamic f()) void



Encodes a FIDL message with multiple parameters.  The callback parameter
provides a decoder that is initialized on the provided Message, which
callers can use to decode specific types.  This functionality (encoding
multiple parameters) is implemented using a callback because each call to
MemberType.encode() must pass in a concrete type, rather than an element
popped from a List<fidltype>.</fidltype>   




##### [envelopeSize](../package-fidl_fidl/envelopeSize.md)([WireFormat](../package-fidl_fidl/WireFormat.md) wireFormat) int



   




##### [handleException](../package-fidl_fidl/handleException.md)(String name, dynamic exception, void close()) void



Calls close and prints the exception.   




##### [performCtrlWithExceptionHandling](../package-fidl_fidl/performCtrlWithExceptionHandling.md)(String name, dynamic ctrl, String type, void additionalErrorListener(Object error, StackTrace stackTrace), void work()) void



Wraps work with common try/catch behaviour and timeline events.   




##### [performWithExceptionHandling](../package-fidl_fidl/performWithExceptionHandling.md)(String name, void work(), void close()) void



Wraps work with common try/catch behaviour and timeline events.   




##### [strictnessFromFlags](../package-fidl_fidl/strictnessFromFlags.md)(int dynamicFlags) [CallStrictness](../package-fidl_fidl/CallStrictness.md)



Extract the CallStrictness from the dynamic flags byte of the message
header.   




##### [strictnessToFlags](../package-fidl_fidl/strictnessToFlags.md)([CallStrictness](../package-fidl_fidl/CallStrictness.md) strictness) int



Convert CallStrictness to a byte that can be inserted into the dynamic flags
portion of a message.   





## Enums

##### [CallStrictness](../package-fidl_fidl/CallStrictness.md)



 


##### [EnvelopeContentLocation](../package-fidl_fidl/EnvelopeContentLocation.md)



 


##### [EnvelopePresence](../package-fidl_fidl/EnvelopePresence.md)



 


##### [FidlErrorCode](../package-fidl_fidl/FidlErrorCode.md)



 


##### [InterfaceState](../package-fidl_fidl/InterfaceState.md)



The different states that an <a href="../package-fidl_fidl/AsyncBinding-class.md">AsyncBinding</a> or <a href="../package-fidl_fidl/AsyncProxy-class.md">AsyncProxy</a> can be in. 


##### [WireFormat](../package-fidl_fidl/WireFormat.md)



 



## Typedefs


    ##### [BitsFactory](../package-fidl_fidl/BitsFactory.md)&lt;{T}> = T Function(int value)
    


       
    




    ##### [EnumFactory](../package-fidl_fidl/EnumFactory.md)&lt;{T}> = T Function(int value)
    


       
    




    ##### [EpitaphHandler](../package-fidl_fidl/EpitaphHandler.md) = void Function(int statusCode)
    


       
    




    ##### [IncomingMessageSink](../package-fidl_fidl/IncomingMessageSink.md) = void Function([IncomingMessage](../package-fidl_fidl/IncomingMessage-class.md) message)
    


       
    




    ##### [OutgoingMessageSink](../package-fidl_fidl/OutgoingMessageSink.md) = void Function([OutgoingMessage](../package-fidl_fidl/OutgoingMessage-class.md) message)
    


       
    




    ##### [StructDecode](../package-fidl_fidl/StructDecode.md)&lt;{T}> = T Function([Decoder](../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)
    


       
    




    ##### [TableFactory](../package-fidl_fidl/TableFactory.md)&lt;{T}> = T Function(Map&lt;int, dynamic> argv, [Map&lt;int, [UnknownRawData](../package-fidl_fidl/UnknownRawData-class.md)> unknownData])
    


       
    




    ##### [UnionFactory](../package-fidl_fidl/UnionFactory.md)&lt;{T}> = T Function(int index, Object data)
    


       
    




## Exceptions / Errors

##### [FidlError](../package-fidl_fidl/FidlError-class.md)



 


##### [FidlRangeCheckError](../package-fidl_fidl/FidlRangeCheckError-class.md)



 


##### [FidlStateException](../package-fidl_fidl/FidlStateException-class.md)



An exception that's thrown if an <a href="../package-fidl_fidl/AsyncBinding-class.md">AsyncBinding</a> or <a href="../package-fidl_fidl/AsyncProxy-class.md">AsyncProxy</a> isn't in the required
state for the requested operation. 


##### [FidlUnrecognizedTransportErrorError](../package-fidl_fidl/FidlUnrecognizedTransportErrorError-class.md)



 


##### [MethodException](../package-fidl_fidl/MethodException-class.md)&lt;T>



If a FIDL method defines an application-level error, this exception will be
thrown with the error as its value. 


##### [UnknownMethodException](../package-fidl_fidl/UnknownMethodException-class.md)



 







