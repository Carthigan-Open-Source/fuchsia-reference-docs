
# AsyncProxy&lt;T> constructor

    *<Null safety>*



AsyncProxy&lt;T>([AsyncProxyController](../../package-fidl_fidl/AsyncProxyController-class.md)&lt;T> ctrl)

<p>Creates a proxy object with the given <code>ctrl</code>.</p>
<p>Rather than creating <a href="../../package-fidl_fidl/Proxy-class.md">Proxy&lt;T&gt;</a> object directly, you typically create
<code>TProxy</code> objects, which are subclasses of <a href="../../package-fidl_fidl/Proxy-class.md">Proxy&lt;T&gt;</a> created by the FIDL
compiler for a specific interface.</p>

## Implementation

```dart
AsyncProxy(this.ctrl);
```


