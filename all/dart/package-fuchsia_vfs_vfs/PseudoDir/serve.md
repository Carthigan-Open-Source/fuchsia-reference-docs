
# serve method



[int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) serve
([InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md) request, {[int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) rights: openRightReadable | openRightWritable})


<p>Serves this <code>request</code> directory over request channel.
Caller may specify the rights granted to the <code>request</code> connection.
If <code>rights</code> is omitted, it defaults to readable and writable.</p>

## Implementation

```dart
int serve(fidl.InterfaceRequest&lt;Node&gt; request,
    {int rights = openRightReadable | openRightWritable}) {
  assert((rights &amp; ~Flags.fsRights) == 0);
  return connect(openFlagDirectory | rights, 0, request);
}
```


