
# VmoFile class


<p>A node which wraps a VMO that can be duplicated when opened.</p>
<p>Reads when opening a <a href="../package-fuchsia_vfs_vfs/VmoFile-class.md">VmoFile</a> as a file are buffered, and repeated reads
will obtain the same information unless the connection is closed between
reads.
A duplicate of the underlying VMO is exposed through <code>Node.Describe</code> when
<a href="../package-fuchsia_vfs_vfs/VmoSharingMode-class.md">VmoSharingMode</a> is <code>shareDuplicate</code>.</p>

**Inheritance**

- [Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html)
- [Vnode](../package-fuchsia_vfs_vfs/Vnode-class.md)
- [PseudoFile](../package-fuchsia_vfs_vfs/PseudoFile-class.md)
- VmoFile






## Constructors

[VmoFile.readOnly](../package-fuchsia_vfs_vfs/VmoFile/VmoFile.readOnly.md) ([Vmo](../zircon/Vmo-class.md) _vmo, [VmoSharingMode](../package-fuchsia_vfs_vfs/VmoSharingMode-class.md) _sharingMode)

Constructor for read-only <a href="../zircon/Vmo-class.md">Vmo</a>   
 


## Properties

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [close](../package-fuchsia_vfs_vfs/PseudoFile/close.md)() void

Close this node and all of its bindings and children.   
_inherited_

##### [connect](../package-fuchsia_vfs_vfs/PseudoFile/connect.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) mode, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request, [[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) parentFlags = Flags.fsRights]) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Connects to this instance of <a href="../package-fuchsia_vfs_vfs/PseudoFile-class.md">PseudoFile</a> and serves <code>fushsia.io.File</code> over fidl.   
_inherited_

##### [describe](../package-fuchsia_vfs_vfs/VmoFile/describe.md)() dynamic

Describes this node. Returns null on error.   
_override_

##### [filterForNodeReference](../package-fuchsia_vfs_vfs/Vnode/filterForNodeReference.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Filter flags when <code>openFlagNodeReference</code> is passed.
This will maintain compatibility with c++ layer.   
_inherited_

##### [inodeNumber](../package-fuchsia_vfs_vfs/PseudoFile/inodeNumber.md)() [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Inode number as defined in io.fidl.   
_inherited_

##### [noSuchMethod](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [open](../package-fuchsia_vfs_vfs/Vnode/open.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) mode, [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) path, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request, [[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) parentFlags = Flags.fsRights]) void

This function is called from <code>fuchsia.io.Directory#open</code>.
This function parses path and opens correct node. [...](../package-fuchsia_vfs_vfs/Vnode/open.md)  
_inherited_

##### [sendErrorEvent](../package-fuchsia_vfs_vfs/Vnode/sendErrorEvent.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) status, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request) void

Create a error node to send onOpen event with failure status.   
_inherited_

##### [toString](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/toString.html)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_

##### [type](../package-fuchsia_vfs_vfs/PseudoFile/type.md)() [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Should be one of [...](../package-fuchsia_vfs_vfs/PseudoFile/type.md)  
_inherited_


## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_





