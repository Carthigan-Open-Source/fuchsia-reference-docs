


# VmoFile class






    *[<Null safety>](https://dart.dev/null-safety)*



<p>A node which wraps a VMO that can be duplicated when opened.</p>
<p>Reads when opening a <a href="../package-fuchsia_vfs_vfs/VmoFile-class.md">VmoFile</a> as a file are buffered, and repeated reads
will obtain the same information unless the connection is closed between
reads.
A duplicate of the underlying VMO is exposed through <code>Node.Describe</code> when
<a href="../package-fuchsia_vfs_vfs/VmoSharingMode.md">VmoSharingMode</a> is <code>shareDuplicate</code>.</p>



**Inheritance**

- Object
- [Vnode](../package-fuchsia_vfs_vfs/Vnode-class.md)
- [PseudoFile](../package-fuchsia_vfs_vfs/PseudoFile-class.md)
- VmoFile








## Constructors

[VmoFile.readOnly](../package-fuchsia_vfs_vfs/VmoFile/VmoFile.readOnly.md) ([Vmo](../zircon/Vmo-class.md) _vmo, [VmoSharingMode](../package-fuchsia_vfs_vfs/VmoSharingMode.md) _sharingMode)

Constructor for read-only <a href="../zircon/Vmo-class.md">Vmo</a>   


## Properties

##### [hashCode](../package-fuchsia_vfs_vfs/Vnode/hashCode.md) &#8594; int



The hash code for this object.  
_read-only, inherited_



##### [runtimeType](../package-fuchsia_vfs_vfs/Vnode/runtimeType.md) &#8594; Type



A representation of the runtime type of the object.  
_read-only, inherited_





## Methods

##### [close](../package-fuchsia_vfs_vfs/PseudoFile/close.md)() void



Close this node and all of its bindings and children.  
_inherited_



##### [connect](../package-fuchsia_vfs_vfs/PseudoFile/connect.md)(dynamic flags, int mode, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request, [dynamic parentFlags]) int



Connects to this instance of <a href="../package-fuchsia_vfs_vfs/PseudoFile-class.md">PseudoFile</a> and serves <code>fidl_fuchsia_io.File</code> over fidl.  
_inherited_



##### [describe](../package-fuchsia_vfs_vfs/VmoFile/describe.md)() dynamic



  
_override_



##### [describe2](../package-fuchsia_vfs_vfs/PseudoFile/describe2.md)() dynamic



  
_inherited_



##### [filterForNodeReference](../package-fuchsia_vfs_vfs/Vnode/filterForNodeReference.md)(dynamic flags) dynamic



Filter flags when <code>OpenFlags.nodeReference</code> is passed.
This will maintain compatibility with c++ layer.  
_inherited_



##### [getBackingMemory](../package-fuchsia_vfs_vfs/VmoFile/getBackingMemory.md)(dynamic flags) [Vmo](../zircon/Vmo-class.md)



  
_override_



##### [getConnectionInfo](../package-fuchsia_vfs_vfs/VmoFile/getConnectionInfo.md)() dynamic



  
_override_



##### [inodeNumber](../package-fuchsia_vfs_vfs/PseudoFile/inodeNumber.md)() int



Inode number as defined in fuchsia.io.  
_inherited_



##### [noSuchMethod](../package-fuchsia_vfs_vfs/Vnode/noSuchMethod.md)(Invocation invocation) dynamic



Invoked when a non-existent method or property is accessed.  
_inherited_



##### [open](../package-fuchsia_vfs_vfs/Vnode/open.md)(dynamic flags, int mode, String path, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request, [dynamic parentFlags]) void



This function is called from <code>fidl_fuchsia_io.Directory#open</code>.
This function parses path and opens correct node.  
_inherited_



##### [sendErrorEvent](../package-fuchsia_vfs_vfs/Vnode/sendErrorEvent.md)(dynamic flags, int status, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request) void



Create a error node to send onOpen event with failure status.  
_inherited_



##### [toString](../package-fuchsia_vfs_vfs/Vnode/toString.md)() String



A string representation of this object.  
_inherited_



##### [type](../package-fuchsia_vfs_vfs/PseudoFile/type.md)() dynamic



  
_inherited_





## Operators

##### [operator ==](../package-fuchsia_vfs_vfs/Vnode/operator_equals.md)(Object other) bool



The equality operator.  
_inherited_















