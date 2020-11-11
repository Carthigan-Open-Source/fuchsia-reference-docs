
# serve method

    *<Null safety>*


void serve
(dynamic request)


<p>Serves root dir to request channel and serve <code>fuchsia.io.Directory</code>
over it.</p>

## Implementation

```dart
void serve(InterfaceRequest<Node> request) {
  _ensureNotClosed();
  _root.serve(request);
}
```


