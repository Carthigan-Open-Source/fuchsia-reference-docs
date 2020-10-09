
# zircon library


<p>The Zircon Dart package contains several libraries required to support
Fuchsia’s lower layer features, E.g. Zircon channels are used for the
transport of the FIDL IPC system. Requiring this package directly should be
rare for most mod or agent authors.</p>

## Classes

##### [Channel](../zircon/Channel-class.md)

Typed wrapper around a Zircon channel object. 

##### [ChannelPair](../zircon/ChannelPair-class.md)

Typed wrapper around a linked pair of channel objects and the
zx_channel_create() syscall used to create them. 

##### [ChannelReader](../zircon/ChannelReader-class.md)

 

##### [ChannelReaderError](../zircon/ChannelReaderError-class.md)

 

##### [EventPair](../zircon/EventPair-class.md)

Typed wrapper around a Zircon eventpair object. 

##### [EventPairPair](../zircon/EventPairPair-class.md)

Typed wrapper around a linked pair of eventpair objects and the
zx_eventpair_create() syscall used to create them. 

##### [FromFileResult](../zircon/FromFileResult-class.md)

 

##### [GetSizeResult](../zircon/GetSizeResult-class.md)

 

##### [Handle](../zircon/Handle-class.md)

 

##### [HandlePairResult](../zircon/HandlePairResult-class.md)

 

##### [HandleResult](../zircon/HandleResult-class.md)

 

##### [HandleWaiter](../zircon/HandleWaiter-class.md)

 

##### [MapResult](../zircon/MapResult-class.md)

 

##### [ReadResult](../zircon/ReadResult-class.md)

 

##### [SizedVmo](../zircon/SizedVmo-class.md)

Typed wrapper around a Zircon vmo object, which also tracks its size. 

##### [Socket](../zircon/Socket-class.md)

Typed wrapper around a Zircon socket object. 

##### [SocketPair](../zircon/SocketPair-class.md)

Typed wrapper around a linked pair of socket objects and the
zx_socket_create() syscall used to create them. 

##### [SocketReader](../zircon/SocketReader-class.md)

 

##### [System](../zircon/System-class.md)

 

##### [Vmo](../zircon/Vmo-class.md)

Typed wrapper around a Zircon vmo object. 

##### [WriteResult](../zircon/WriteResult-class.md)

 

##### [ZX](../zircon/ZX-class.md)

 






## Functions

##### [getStringForStatus](../zircon/getStringForStatus.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) status) [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

   




## Typedefs

##### [AsyncWaitCallback](../zircon/AsyncWaitCallback.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) status, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) pending) void

   


##### [ChannelReaderErrorHandler](../zircon/ChannelReaderErrorHandler.md)([ChannelReaderError](../zircon/ChannelReaderError-class.md) error) void

   


##### [ChannelReaderReadableHandler](../zircon/ChannelReaderReadableHandler.md)() void

   


##### [SocketReaderErrorHandler](../zircon/SocketReaderErrorHandler.md)([SocketReaderError](../zircon/SocketReaderError-class.md) error) void

   


##### [SocketReaderReadableHandler](../zircon/SocketReaderReadableHandler.md)() void

   



## Exceptions / Errors

##### [SocketReaderError](../zircon/SocketReaderError-class.md)

 

##### [ZirconApiError](../zircon/ZirconApiError-class.md)

 

##### [ZxStatusException](../zircon/ZxStatusException-class.md)

An exception representing an error returned as an zx_status_t. 


