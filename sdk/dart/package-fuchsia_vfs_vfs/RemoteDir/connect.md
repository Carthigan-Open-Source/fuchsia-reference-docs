


# connect method




    *[<Null safety>](https://dart.dev/null-safety)*



- @override

int connect
(int flags, int mode, [InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md) request, [int parentFlags = Flags.fsRightsDefault])

_override_



<p>Connect to this vnode.
All flags and modes are defined in
<a href="https://fuchsia.googlesource.com/fuchsia/+/HEAD/zircon/system/fidl/fuchsia-io/io.fidl">https://fuchsia.googlesource.com/fuchsia/+/HEAD/zircon/system/fidl/fuchsia-io/io.fidl</a></p>
<p>By default param <code>#parentFlags</code> is all rights, so that open will allow
all rights requested on the incoming <code>request</code>.
This param is used by clone to restrict cloning.</p>



## Implementation

```dart
@override
int connect(int flags, int mode, request,
    [int parentFlags = Flags.fsRightsDefault]) {
  // Called when a PseudoDir needs to open this directory
  open(flags, mode, '.', request);
  return ZX.OK;
}
```







