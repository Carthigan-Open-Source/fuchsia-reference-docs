
# request method

    *<Null safety>*


dynamic request
()


<p>Takes ownership of the Directory's request object for binding
to another processes outgoing services.</p>
<p>The returned <code>InterfaceRequest</code> object is suitable to pass to
an object which can bind the directory.</p>
<p>Subsequent calls to this method throw a FidlStateException</p>

## Implementation

```dart
InterfaceRequest<Node> request() =>
    InterfaceRequest(_dirProxy.ctrl.request().passChannel());
```


