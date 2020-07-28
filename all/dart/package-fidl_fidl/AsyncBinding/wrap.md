
# wrap method



[InterfaceHandle](../../package-fidl_fidl/InterfaceHandle-class.md)&lt;T> wrap
(T impl)


<p>Returns an interface handle whose peer is bound to the given object.</p>
<p>Creates a channel pair, binds one of the channels to this object, and
returns the other channel. Messages sent over the returned channel will be
decoded and dispatched to <code>impl</code>.</p>
<p>The <code>impl</code> parameter must not be null.</p>

## Implementation

```dart
InterfaceHandle&lt;T&gt; wrap(T impl) {
  if (!isUnbound) {
    throw FidlStateException(&quot;AsyncBinding&lt;${$interfaceName}&gt; isn&#39;t unbound&quot;);
  }
  ChannelPair pair = ChannelPair();
  if (pair.status != ZX.OK) {
    throw Exception(
        &quot;AsyncBinding&lt;${$interfaceName}&gt; couldn&#39;t create channel: ${getStringForStatus(pair.status)}&quot;);
  }
  _impl = impl;
  _reader.bind(pair.first);

  state = InterfaceState.bound;

  return InterfaceHandle&lt;T&gt;(pair.second);
}
```


