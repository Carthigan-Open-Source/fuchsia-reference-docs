


# IncomingMessage.fromReadEtcResult constructor







IncomingMessage.fromReadEtcResult([ReadEtcResult](../../zircon/ReadEtcResult-class.md) result)





## Implementation

```dart
IncomingMessage.fromReadEtcResult(ReadEtcResult result)
    : assert(result.status == ZX.OK),
      handleInfos = result.handleInfos,
      super(result.bytes);
```







