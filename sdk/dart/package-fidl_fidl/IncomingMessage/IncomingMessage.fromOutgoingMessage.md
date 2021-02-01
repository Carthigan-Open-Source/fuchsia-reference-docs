
# IncomingMessage.fromOutgoingMessage constructor

    *<Null safety>*

- @visibleForTesting


IncomingMessage.fromOutgoingMessage([OutgoingMessage](../../package-fidl_fidl/OutgoingMessage-class.md) outgoingMessage)


## Implementation

```dart
@visibleForTesting
IncomingMessage.fromOutgoingMessage(OutgoingMessage outgoingMessage)
    : super(outgoingMessage.data, outgoingMessage.handles);
```


