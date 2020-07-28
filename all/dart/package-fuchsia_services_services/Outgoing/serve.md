
# serve method



void serve
([InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md) request)


<p>Serves root dir to request channel and serve <code>fuchsia.io.Directory</code>
over it.</p>

## Implementation

```dart
void serve(InterfaceRequest&lt;Node&gt; request) {
  _ensureNotClosed();
  _root.serve(request);
}
```


