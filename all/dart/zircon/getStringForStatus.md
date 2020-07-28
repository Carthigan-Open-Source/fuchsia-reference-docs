
# getStringForStatus function



[String](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/String-class.html) getStringForStatus
([int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) status)


## Implementation

```dart
String getStringForStatus(int status) {
  switch (status) {
    case ZX.OK:
      return &#39;OK&#39;;
    case ZX.ERR_INTERNAL:
      return &#39;ERR_INTERNAL&#39;;
    case ZX.ERR_NOT_SUPPORTED:
      return &#39;ERR_NOT_SUPPORTED&#39;;
    case ZX.ERR_NO_RESOURCES:
      return &#39;ERR_NO_RESOURCES&#39;;
    case ZX.ERR_NO_MEMORY:
      return &#39;ERR_NO_MEMORY&#39;;
    case ZX.ERR_INTERNAL_INTR_RETRY:
      return &#39;ERR_INTERNAL_INTR_RETRY&#39;;
    case ZX.ERR_INVALID_ARGS:
      return &#39;ERR_INVALID_ARGS&#39;;
    case ZX.ERR_BAD_HANDLE:
      return &#39;ERR_BAD_HANDLE&#39;;
    case ZX.ERR_WRONG_TYPE:
      return &#39;ERR_WRONG_TYPE&#39;;
    case ZX.ERR_BAD_SYSCALL:
      return &#39;ERR_BAD_SYSCALL&#39;;
    case ZX.ERR_OUT_OF_RANGE:
      return &#39;ERR_OUT_OF_RANGE&#39;;
    case ZX.ERR_BUFFER_TOO_SMALL:
      return &#39;ERR_BUFFER_TOO_SMALL&#39;;
    case ZX.ERR_BAD_STATE:
      return &#39;ERR_BAD_STATE&#39;;
    case ZX.ERR_TIMED_OUT:
      return &#39;ERR_TIMED_OUT&#39;;
    case ZX.ERR_SHOULD_WAIT:
      return &#39;ERR_SHOULD_WAIT&#39;;
    case ZX.ERR_CANCELED:
      return &#39;ERR_CANCELED&#39;;
    case ZX.ERR_PEER_CLOSED:
      return &#39;ERR_PEER_CLOSED&#39;;
    case ZX.ERR_NOT_FOUND:
      return &#39;ERR_NOT_FOUND&#39;;
    case ZX.ERR_ALREADY_EXISTS:
      return &#39;ERR_ALREADY_EXISTS&#39;;
    case ZX.ERR_ALREADY_BOUND:
      return &#39;ERR_ALREADY_BOUND&#39;;
    case ZX.ERR_UNAVAILABLE:
      return &#39;ERR_UNAVAILABLE&#39;;
    case ZX.ERR_ACCESS_DENIED:
      return &#39;ERR_ACCESS_DENIED&#39;;
    case ZX.ERR_IO:
      return &#39;ERR_IO&#39;;
    case ZX.ERR_IO_REFUSED:
      return &#39;ERR_IO_REFUSED&#39;;
    case ZX.ERR_IO_DATA_INTEGRITY:
      return &#39;ERR_IO_DATA_INTEGRITY&#39;;
    case ZX.ERR_IO_DATA_LOSS:
      return &#39;ERR_IO_DATA_LOSS&#39;;
    case ZX.ERR_IO_NOT_PRESENT:
      return &#39;ERR_IO_NOT_PRESENT&#39;;
    case ZX.ERR_IO_OVERRUN:
      return &#39;ERR_IO_OVERRUN&#39;;
    case ZX.ERR_IO_MISSED_DEADLINE:
      return &#39;ERR_IO_MISSED_DEADLINE&#39;;
    case ZX.ERR_IO_INVALID:
      return &#39;ERR_IO_INVALID&#39;;
    case ZX.ERR_BAD_PATH:
      return &#39;ERR_BAD_PATH&#39;;
    case ZX.ERR_NOT_DIR:
      return &#39;ERR_NOT_DIR&#39;;
    case ZX.ERR_NOT_FILE:
      return &#39;ERR_NOT_FILE&#39;;
    case ZX.ERR_FILE_BIG:
      return &#39;ERR_FILE_BIG&#39;;
    case ZX.ERR_NO_SPACE:
      return &#39;ERR_NO_SPACE&#39;;
    case ZX.ERR_NOT_EMPTY:
      return &#39;ERR_NOT_EMPTY&#39;;
    case ZX.ERR_STOP:
      return &#39;ERR_STOP&#39;;
    case ZX.ERR_NEXT:
      return &#39;ERR_NEXT&#39;;
    case ZX.ERR_ASYNC:
      return &#39;ERR_ASYNC&#39;;
    case ZX.ERR_PROTOCOL_NOT_SUPPORTED:
      return &#39;ERR_PROTOCOL_NOT_SUPPORTED&#39;;
    case ZX.ERR_ADDRESS_UNREACHABLE:
      return &#39;ERR_ADDRESS_UNREACHABLE&#39;;
    case ZX.ERR_ADDRESS_IN_USE:
      return &#39;ERR_ADDRESS_IN_USE&#39;;
    case ZX.ERR_NOT_CONNECTED:
      return &#39;ERR_NOT_CONNECTED&#39;;
    case ZX.ERR_CONNECTION_REFUSED:
      return &#39;ERR_CONNECTION_REFUSED&#39;;
    case ZX.ERR_CONNECTION_RESET:
      return &#39;ERR_CONNECTION_RESET&#39;;
    case ZX.ERR_CONNECTION_ABORTED:
      return &#39;ERR_CONNECTION_ABORTED&#39;;
    default:
      return &#39;(unknown: $status)&#39;;
  }
}
```


