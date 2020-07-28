
# unbind method



[InterfaceHandle](../../package-fidl_fidl/InterfaceHandle-class.md)&lt;T> unbind
()


<p>Unbinds the proxy and returns the unbound channel as an interface handle.</p>
<p>Calls on the proxy will no longer be encoded as messages on the bound
channel.</p>
<p>The proxy must have previously been bound (e.g., using <a href="../../package-fidl_fidl/AsyncProxyController/bind.md">bind</a>).</p>

## Implementation

```dart
InterfaceHandle&lt;T&gt; unbind() {
  if (!isBound) {
    throw FidlStateException(
        &quot;AsyncProxyController&lt;${$interfaceName}&gt; isn&#39;t bound&quot;);
  }
  if (!_reader.isBound) {
    throw FidlError(
        &quot;AsyncProxyController&lt;${$interfaceName}&gt; reader isn&#39;t bound&quot;);
  }

  state = InterfaceState.closed;

  return InterfaceHandle&lt;T&gt;(_reader.unbind());
}
```


