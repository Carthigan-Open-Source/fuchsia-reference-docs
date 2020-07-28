
# sendMessage method



void sendMessage
([Message](../../package-fidl_fidl/Message-class.md) message)


<p>Sends the given messages over the bound channel.</p>
<p>Used by subclasses of <a href="../../package-fidl_fidl/Proxy-class.md">Proxy&lt;T&gt;</a> to send encoded messages.</p>

## Implementation

```dart
void sendMessage(Message message) {
  if (!_reader.isBound) {
    proxyError(FidlStateException(
        &#39;AsyncProxyController&lt;${$interfaceName}&gt; is closed.&#39;));
    return;
  }
  final int status = _reader.channel.write(message.data, message.handles);
  if (status != ZX.OK) {
    proxyError(FidlError(
        &#39;AsyncProxyController&lt;${$interfaceName}&gt; failed to write to channel: ${_reader.channel} (status: $status)&#39;));
  }
}
```


