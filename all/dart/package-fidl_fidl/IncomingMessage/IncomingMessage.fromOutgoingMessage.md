
# IncomingMessage.fromOutgoingMessage constructor

    *<Null safety>*

- @visibleForTesting


IncomingMessage.fromOutgoingMessage([OutgoingMessage](../../package-fidl_fidl/OutgoingMessage-class.md) outgoingMessage)


## Implementation

```dart
@visibleForTesting
IncomingMessage.fromOutgoingMessage(OutgoingMessage outgoingMessage)
    : handleInfos = outgoingMessage.handles
          .map((handle) =>
              HandleInfo(handle, ZX.OBJ_TYPE_NONE, ZX.RIGHT_SAME_RIGHTS))
          .toList(),
      super(outgoingMessage.data);
```


