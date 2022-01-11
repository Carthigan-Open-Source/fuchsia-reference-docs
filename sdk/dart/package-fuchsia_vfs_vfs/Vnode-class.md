


# Vnode class






    *[<Null safety>](https://dart.dev/null-safety)*



<p>This interface declares a abstract Vnode class with
common operations that may be overwritten.</p>
<p>These nodes can be added to <a href="../package-fuchsia_vfs_vfs/PseudoDir-class.md">PseudoDir</a> and can be accessed from filesystem.</p>





**Implementers**

- [PseudoDir](../package-fuchsia_vfs_vfs/PseudoDir-class.md)
- [PseudoFile](../package-fuchsia_vfs_vfs/PseudoFile-class.md)
- [RemoteDir](../package-fuchsia_vfs_vfs/RemoteDir-class.md)
- [Service](../package-fuchsia_vfs_vfs/Service-class.md)



## Constructors

[Vnode](../package-fuchsia_vfs_vfs/Vnode/Vnode.md) ()

    


## Properties

##### [hashCode](../package-fuchsia_vfs_vfs/Vnode/hashCode.md) &#8594; int



The hash code for this object. [...](../package-fuchsia_vfs_vfs/Vnode/hashCode.md)  
_read-only, inherited_



##### [runtimeType](../package-fuchsia_vfs_vfs/Vnode/runtimeType.md) &#8594; Type



A representation of the runtime type of the object.   
_read-only, inherited_




## Methods

##### [close](../package-fuchsia_vfs_vfs/Vnode/close.md)() void



Close this node and all of its bindings and children.   




##### [connect](../package-fuchsia_vfs_vfs/Vnode/connect.md)(int flags, int mode, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request, [int parentFlags = Flags.fsRightsDefault]) int



Connect to this vnode.
All flags and modes are defined in
<a href="https://fuchsia.googlesource.com/fuchsia/+/HEAD/zircon/system/fidl/fuchsia-io/io.fidl">https://fuchsia.googlesource.com/fuchsia/+/HEAD/zircon/system/fidl/fuchsia-io/io.fidl</a> [...](../package-fuchsia_vfs_vfs/Vnode/connect.md)  




##### [filterForNodeReference](../package-fuchsia_vfs_vfs/Vnode/filterForNodeReference.md)(int flags) int



Filter flags when <code>openFlagNodeReference</code> is passed.
This will maintain compatibility with c++ layer.   




##### [inodeNumber](../package-fuchsia_vfs_vfs/Vnode/inodeNumber.md)() int



Inode number as defined in io.fidl.   




##### [noSuchMethod](../package-fuchsia_vfs_vfs/Vnode/noSuchMethod.md)(Invocation invocation) dynamic



Invoked when a non-existent method or property is accessed. [...](../package-fuchsia_vfs_vfs/Vnode/noSuchMethod.md)  
_inherited_



##### [open](../package-fuchsia_vfs_vfs/Vnode/open.md)(int flags, int mode, String path, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request, [int parentFlags = Flags.fsRightsDefault]) void



This function is called from <code>fidl_fuchsia_io.Directory#open</code>.
This function parses path and opens correct node. [...](../package-fuchsia_vfs_vfs/Vnode/open.md)  




##### [sendErrorEvent](../package-fuchsia_vfs_vfs/Vnode/sendErrorEvent.md)(int flags, int status, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request) void



Create a error node to send onOpen event with failure status.   




##### [toString](../package-fuchsia_vfs_vfs/Vnode/toString.md)() String



A string representation of this object. [...](../package-fuchsia_vfs_vfs/Vnode/toString.md)  
_inherited_



##### [type](../package-fuchsia_vfs_vfs/Vnode/type.md)() int



Should be one of [...](../package-fuchsia_vfs_vfs/Vnode/type.md)  





## Operators

##### [operator ==](../package-fuchsia_vfs_vfs/Vnode/operator_equals.md)(Object other) bool



The equality operator. [...](../package-fuchsia_vfs_vfs/Vnode/operator_equals.md)  
_inherited_











