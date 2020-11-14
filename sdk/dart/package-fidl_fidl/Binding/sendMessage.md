
# sendMessage method

    *<Null safety>*


void sendMessage
([Message](../../package-fidl_fidl/Message-class.md) response)


<p>Sends the given message over the bound channel.</p>
<p>If the channel is not bound, the handles inside the message are closed and
the message itself is discarded.</p>

## Implementation

```dart
void sendMessage(Message response) {
  if (!_reader.isBound) {
    response.closeHandles();
    return;
  }
  _reader.channel!.write(response.data, response.handles);
}
```


