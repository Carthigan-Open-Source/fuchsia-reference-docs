
# handleMessage method

    *<Null safety>*

- @protected

void handleMessage
([Message](../../package-fidl_fidl/Message-class.md) message, [MessageSink](../../package-fidl_fidl/MessageSink.md) respond)
_@protected_

<p>Decodes the given message and dispatches the decoded message to <a href="../../package-fidl_fidl/AsyncBinding/impl.md">impl</a>.</p>
<p>This function is called by this object whenever a message arrives over a
bound channel.</p>

## Implementation

```dart
@protected
void handleMessage(Message message, MessageSink respond);
```


