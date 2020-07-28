
# Outgoing constructor




Outgoing()

<p>This will setup outgoing directory and add required
directories to root of this class.</p>
<p>This class will throw an Exception if its methods are called
after it is closed. Calling close twice doesn't cause exception.</p>

## Implementation

```dart
Outgoing() {
  &#47;&#47; TODO(CF-540): remove &#39;public&#39; after transition is complete
  _root
    ..addNode(&#39;public&#39;, _public)
    ..addNode(&#39;svc&#39;, _public)
    ..addNode(&#39;debug&#39;, _debug)
    ..addNode(&#39;diagnostics&#39;, _diagnostics)
    ..addNode(&#39;ctrl&#39;, _ctrl);
}
```


