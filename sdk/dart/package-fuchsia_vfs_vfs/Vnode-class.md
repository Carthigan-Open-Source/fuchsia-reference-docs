
# Vnode class


<p>This interface declares a abstract Vnode class with
common operations that may be overwritten.</p>
<p>These nodes can be added to <a href="../package-fuchsia_vfs_vfs/PseudoDir-class.md">PseudoDir</a> and can be accessed from filesystem.</p>




**Implementers**

- [PseudoDir](../package-fuchsia_vfs_vfs/PseudoDir-class.md)
- [PseudoFile](../package-fuchsia_vfs_vfs/PseudoFile-class.md)
- [Service](../package-fuchsia_vfs_vfs/Service-class.md)



## Constructors

[Vnode](../package-fuchsia_vfs_vfs/Vnode/Vnode.md) ()

   
 


## Properties

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [close](../package-fuchsia_vfs_vfs/Vnode/close.md)() void

Close this node and all of its bindings and children.   


##### [connect](../package-fuchsia_vfs_vfs/Vnode/connect.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) mode, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request, [[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) parentFlags = Flags.fsRights]) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Connect to this vnode.
All flags and modes are defined in
<a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-io/io.fidl">https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-io/io.fidl</a> [...](../package-fuchsia_vfs_vfs/Vnode/connect.md)  


##### [filterForNodeReference](../package-fuchsia_vfs_vfs/Vnode/filterForNodeReference.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Filter flags when <code>openFlagNodeReference</code> is passed.
This will maintain compatibility with c++ layer.   


##### [inodeNumber](../package-fuchsia_vfs_vfs/Vnode/inodeNumber.md)() [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Inode number as defined in io.fidl.   


##### [noSuchMethod](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [open](../package-fuchsia_vfs_vfs/Vnode/open.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) mode, [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) path, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request, [[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) parentFlags = Flags.fsRights]) void

This function is called from <code>fuchsia.io.Directory#open</code>.
This function parses path and opens correct node. [...](../package-fuchsia_vfs_vfs/Vnode/open.md)  


##### [sendErrorEvent](../package-fuchsia_vfs_vfs/Vnode/sendErrorEvent.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) status, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request) void

Create a error node to send onOpen event with failure status.   


##### [toString](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/toString.html)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_

##### [type](../package-fuchsia_vfs_vfs/Vnode/type.md)() [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Should be one of [...](../package-fuchsia_vfs_vfs/Vnode/type.md)  



## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_





