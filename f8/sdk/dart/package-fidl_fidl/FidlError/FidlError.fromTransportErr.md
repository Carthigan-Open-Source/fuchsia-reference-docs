


# FidlError.fromTransportErr constructor







FidlError.fromTransportErr([TransportErr](../../package-fidl_fidl/TransportErr.md) transportErr)





## Implementation

```dart
factory FidlError.fromTransportErr(TransportErr transportErr) {
  switch (transportErr) {
    case TransportErr.unknownMethod:
      return const UnknownMethodException();
  }
}
```







