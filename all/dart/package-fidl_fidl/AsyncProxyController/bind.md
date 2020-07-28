
# bind method



void bind
([InterfaceHandle](../../package-fidl_fidl/InterfaceHandle-class.md)&lt;T> interfaceHandle)


<p>Binds the proxy to the given interface handle.</p>
<p>Calls to the proxy will be encoded as messages and sent over the channel
underlying the given interface handle.</p>
<p>This object must not already be bound.</p>
<p>The <code>interfaceHandle</code> parameter must not be null. The <code>channel</code> property
of the given <code>interfaceHandle</code> must not be null.</p>

## Implementation

```dart
void bind(InterfaceHandle&lt;T&gt; interfaceHandle) {
  if (!isUnbound) {
    throw FidlStateException(
        &quot;AsyncProxyController&lt;${$interfaceName}&gt; isn&#39;t unbound&quot;);
  }
  if (interfaceHandle == null) {
    throw FidlError(
        &quot;AsyncProxyController&lt;${$interfaceName}&gt; can&#39;t bind to null InterfaceHandle&quot;);
  }
  if (interfaceHandle.channel == null) {
    throw FidlError(
        &quot;AsyncProxyController&lt;${$interfaceName}&gt; can&#39;t bind to null InterfaceHandle channel&quot;);
  }

  _reader.bind(interfaceHandle.passChannel());
  state = InterfaceState.bound;
}
```


