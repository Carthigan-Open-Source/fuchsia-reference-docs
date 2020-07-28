
# close method



void close
()


<p>Close the channel bound to the proxy.</p>
<p>The proxy must have previously been bound (e.g., using <a href="../../package-fidl_fidl/ProxyController/bind.md">bind</a>).</p>

## Implementation

```dart
void close() {
  if (isBound) {
    if (_pendingResponsesCount &gt; 0) {
      proxyError(&#39;The proxy is closed.&#39;);
    }
    _reset();
    _reader.close();

    if (onClose != null) {
      onClose();
    }
  }
}
```


