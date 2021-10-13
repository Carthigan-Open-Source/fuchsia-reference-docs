


# Proxy&lt;T> constructor







Proxy&lt;T>([ProxyController](../../package-fidl_fidl/ProxyController-class.md)&lt;T> ctrl)


<p>Creates a proxy object with the given <a href="../../package-fidl_fidl/Proxy/ctrl.md">ctrl</a>.</p>
<p>Rather than creating <a href="../../package-fidl_fidl/Proxy-class.md">Proxy&lt;T&gt;</a> object directly, you typically create
<code>TProxy</code> objects, which are subclasses of <a href="../../package-fidl_fidl/Proxy-class.md">Proxy&lt;T&gt;</a> created by the FIDL
compiler for a specific interface.</p>



## Implementation

```dart
Proxy(this.ctrl);
```







