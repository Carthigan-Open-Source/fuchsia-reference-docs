
# sendMessageWithResponse method



void sendMessageWithResponse
([Message](../../package-fidl_fidl/Message-class.md) message, [Function](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/Function-class.html) callback)


<p>Sends the given messages over the bound channel and registers a callback
to handle the response.</p>
<p>Used by subclasses of <a href="../../package-fidl_fidl/Proxy-class.md">Proxy&lt;T&gt;</a> to send encoded messages.</p>

## Implementation

```dart
void sendMessageWithResponse(Message message, Function callback) {
  if (!_reader.isBound) {
    proxyError(&#39;The sender is closed.&#39;);
    return;
  }

  const int _kUserspaceTxidMask = 0x7FFFFFFF;

  int txid = _nextTxid++ &amp; _kUserspaceTxidMask;
  while (txid == 0 || _callbackMap.containsKey(txid))
    txid = _nextTxid++ &amp; _kUserspaceTxidMask;
  message.txid = txid;
  final int status = _reader.channel.write(message.data, message.handles);

  if (status != ZX.OK) {
    proxyError(
        &#39;Failed to write to channel: ${_reader.channel} (status: $status)&#39;);
    return;
  }

  _callbackMap[message.txid] = callback;
  _pendingResponsesCount++;
}
```


