


# PseudoVmoFile class






    *[<Null safety>](https://dart.dev/null-safety)*



<p>A <a href="../package-fuchsia_vfs_vfs/PseudoVmoFile-class.md">PseudoVmoFile</a> is a <a href="../package-fuchsia_vfs_vfs/VmoFile-class.md">VmoFile</a> typed <a href="../package-fuchsia_vfs_vfs/PseudoFile-class.md">PseudoFile</a> whose content is read
from a <a href="../zircon/Vmo-class.md">Vmo</a> dynamically produced by a supplied callback.</p>
<p>Each FIDL connection to a <a href="../package-fuchsia_vfs_vfs/PseudoVmoFile-class.md">PseudoVmoFile</a> calls the supplied callback once
and reads the content of the produced <a href="../zircon/Vmo-class.md">Vmo</a> into a buffer. Therefore,
connection order is important.</p>
<p>Reads on each connection are seperately buffered.</p>


**Inheritance**

- Object
- [Vnode](../package-fuchsia_vfs_vfs/Vnode-class.md)
- [PseudoFile](../package-fuchsia_vfs_vfs/PseudoFile-class.md)
- PseudoVmoFile






## Constructors

[PseudoVmoFile.readOnly](../package-fuchsia_vfs_vfs/PseudoVmoFile/PseudoVmoFile.readOnly.md) ([VmoFn](../package-fuchsia_vfs_vfs/VmoFn.md)? _vmoFn)

Constructor for read-only <a href="../zircon/Vmo-class.md">Vmo</a> [...](../package-fuchsia_vfs_vfs/PseudoVmoFile/PseudoVmoFile.readOnly.md)   


## Properties

##### [hashCode](../package-fuchsia_vfs_vfs/Vnode/hashCode.md) &#8594; int



The hash code for this object. [...](../package-fuchsia_vfs_vfs/Vnode/hashCode.md)  
_read-only, inherited_



##### [runtimeType](../package-fuchsia_vfs_vfs/Vnode/runtimeType.md) &#8594; Type



A representation of the runtime type of the object.   
_read-only, inherited_




## Methods

##### [close](../package-fuchsia_vfs_vfs/PseudoFile/close.md)() void



Close this node and all of its bindings and children.   
_inherited_



##### [connect](../package-fuchsia_vfs_vfs/PseudoFile/connect.md)(int flags, int mode, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request, [int parentFlags = Flags.fsRightsDefault]) int



Connects to this instance of <a href="../package-fuchsia_vfs_vfs/PseudoFile-class.md">PseudoFile</a> and serves <code>fidl_fuchsia_io.File</code> over fidl.   
_inherited_



##### [describe](../package-fuchsia_vfs_vfs/PseudoVmoFile/describe.md)() dynamic



   
_override_



##### [describe2](../package-fuchsia_vfs_vfs/PseudoVmoFile/describe2.md)(dynamic query) dynamic



   
_override_



##### [filterForNodeReference](../package-fuchsia_vfs_vfs/Vnode/filterForNodeReference.md)(int flags) int



Filter flags when <code>openFlagNodeReference</code> is passed.
This will maintain compatibility with c++ layer.   
_inherited_



##### [inodeNumber](../package-fuchsia_vfs_vfs/PseudoFile/inodeNumber.md)() int



Inode number as defined in fuchsia.io.   
_inherited_



##### [noSuchMethod](../package-fuchsia_vfs_vfs/Vnode/noSuchMethod.md)(Invocation invocation) dynamic



Invoked when a non-existent method or property is accessed. [...](../package-fuchsia_vfs_vfs/Vnode/noSuchMethod.md)  
_inherited_



##### [open](../package-fuchsia_vfs_vfs/Vnode/open.md)(int flags, int mode, String path, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request, [int parentFlags = Flags.fsRightsDefault]) void



This function is called from <code>fidl_fuchsia_io.Directory#open</code>.
This function parses path and opens correct node. [...](../package-fuchsia_vfs_vfs/Vnode/open.md)  
_inherited_



##### [sendErrorEvent](../package-fuchsia_vfs_vfs/Vnode/sendErrorEvent.md)(int flags, int status, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request) void



Create a error node to send onOpen event with failure status.   
_inherited_



##### [toString](../package-fuchsia_vfs_vfs/Vnode/toString.md)() String



A string representation of this object. [...](../package-fuchsia_vfs_vfs/Vnode/toString.md)  
_inherited_



##### [type](../package-fuchsia_vfs_vfs/PseudoFile/type.md)() int



Should be one of [...](../package-fuchsia_vfs_vfs/PseudoFile/type.md)  
_inherited_




## Operators

##### [operator ==](../package-fuchsia_vfs_vfs/Vnode/operator_equals.md)(Object other) bool



The equality operator. [...](../package-fuchsia_vfs_vfs/Vnode/operator_equals.md)  
_inherited_











