
# handleMessage method

    *<Null safety>*

- @protected

void handleMessage
([IncomingMessage](../../package-fidl_fidl/IncomingMessage-class.md) message, [OutgoingMessageSink](../../package-fidl_fidl/OutgoingMessageSink.md) respond)
_@protected_

<p>Decodes the given message and dispatches the decoded message to <a href="../../package-fidl_fidl/AsyncBinding/impl.md">impl</a>.</p>
<p>This function is called by this object whenever a message arrives over a
bound channel.</p>

## Implementation

```dart
@protected
void handleMessage(IncomingMessage message, OutgoingMessageSink respond);
```


