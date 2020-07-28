
# sendMessageWithResponse method



void sendMessageWithResponse
([Message](../../package-fidl_fidl/Message-class.md) message, [Completer](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-async/Completer-class.html) completer)


<p>Sends the given messages over the bound channel and registers a Completer
to handle the response.</p>
<p>Used by subclasses of <a href="../../package-fidl_fidl/AsyncProxy-class.md">AsyncProxy&lt;T&gt;</a> to send encoded messages.</p>

## Implementation

```dart
void sendMessageWithResponse(Message message, Completer&lt;dynamic&gt; completer) {
  if (!_reader.isBound) {
    proxyError(FidlStateException(
        &#39;AsyncProxyController&lt;${$interfaceName}&gt; is closed.&#39;));
    return;
  }

  const int _userspaceTxidMask = 0x7FFFFFFF;

  int txid = _nextTxid++ &amp; _userspaceTxidMask;
  while (txid == 0 || _completerMap.containsKey(txid))
    txid = _nextTxid++ &amp; _userspaceTxidMask;
  message.txid = txid;
  _completerMap[message.txid] = completer;
  final int status = _reader.channel.write(message.data, message.handles);

  if (status != ZX.OK) {
    proxyError(FidlError(
        &#39;AsyncProxyController&lt;${$interfaceName}&gt; failed to write to channel: ${_reader.channel} (status: $status)&#39;));
    return;
  }
}
```


