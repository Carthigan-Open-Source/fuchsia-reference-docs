
# vfs library



## Classes

##### [ComposedPseudoDir](../package-fuchsia_vfs_vfs/ComposedPseudoDir-class.md)

A <a href="../package-fuchsia_vfs_vfs/PseudoDir-class.md">PseudoDir</a> which will pass requests for inherited nodes to the underlying
<code>fidl_io.Directory</code>. [...](../package-fuchsia_vfs_vfs/ComposedPseudoDir-class.md)

##### [PseudoDir](../package-fuchsia_vfs_vfs/PseudoDir-class.md)

A <a href="../package-fuchsia_vfs_vfs/PseudoDir-class.md">PseudoDir</a> is a directory-like object whose entries are constructed
by a program at runtime.  The client can lookup, enumerate, and watch these
directory entries but it cannot create, remove, or rename them. [...](../package-fuchsia_vfs_vfs/PseudoDir-class.md)

##### [PseudoFile](../package-fuchsia_vfs_vfs/PseudoFile-class.md)

A <a href="../package-fuchsia_vfs_vfs/PseudoFile-class.md">PseudoFile</a> is a file-like object whose content is generated and modified
dynamically on-the-fly by invoking handler functions rather than being
directly persisted as a sequence of bytes. [...](../package-fuchsia_vfs_vfs/PseudoFile-class.md)

##### [PseudoVmoFile](../package-fuchsia_vfs_vfs/PseudoVmoFile-class.md)

A <a href="../package-fuchsia_vfs_vfs/PseudoVmoFile-class.md">PseudoVmoFile</a> is a <a href="../package-fuchsia_vfs_vfs/VmoFile-class.md">VmoFile</a> typed <a href="../package-fuchsia_vfs_vfs/PseudoFile-class.md">PseudoFile</a> whose content is read
from a <a href="../zircon/Vmo-class.md">Vmo</a> dynamically produced by a supplied callback. [...](../package-fuchsia_vfs_vfs/PseudoVmoFile-class.md)

##### [Service](../package-fuchsia_vfs_vfs/Service-class.md)&lt;T>

A node which binds a channel to a service implementation when opened. 

##### [VmoFile](../package-fuchsia_vfs_vfs/VmoFile-class.md)

A node which wraps a VMO that can be duplicated when opened. [...](../package-fuchsia_vfs_vfs/VmoFile-class.md)

##### [Vnode](../package-fuchsia_vfs_vfs/Vnode-class.md)

This interface declares a abstract Vnode class with
common operations that may be overwritten. [...](../package-fuchsia_vfs_vfs/Vnode-class.md)







## Enums

##### [VmoSharingMode](../package-fuchsia_vfs_vfs/VmoSharingMode-class.md)

Specifies how a VMO wrapped by <a href="../package-fuchsia_vfs_vfs/VmoFile-class.md">VmoFile</a> may be shared. 


## Typedefs

##### [Connector](../package-fuchsia_vfs_vfs/Connector.md)&lt;T>([InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md)&lt;T> request) void

Function passed by service implementation which can be
used to serve connection over <code>request</code>.   


##### [ReadFn](../package-fuchsia_vfs_vfs/ReadFn.md)() [Uint8List](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-typed_data/Uint8List-class.html)

   


##### [ReadFnStr](../package-fuchsia_vfs_vfs/ReadFnStr.md)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

   


##### [VmoFn](../package-fuchsia_vfs_vfs/VmoFn.md)() [Vmo](../zircon/Vmo-class.md)

   


##### [WriteFn](../package-fuchsia_vfs_vfs/WriteFn.md)([Uint8List](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-typed_data/Uint8List-class.html)) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

   


##### [WriteFnStr](../package-fuchsia_vfs_vfs/WriteFnStr.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

   




