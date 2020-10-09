
# PseudoDir class


<p>A <a href="../package-fuchsia_vfs_vfs/PseudoDir-class.md">PseudoDir</a> is a directory-like object whose entries are constructed
by a program at runtime.  The client can lookup, enumerate, and watch these
directory entries but it cannot create, remove, or rename them.</p>
<p>This class is designed to allow programs to publish a relatively small number
of entries (up to a few hundreds) such as services, file-system roots,
debugging <a href="../package-fuchsia_vfs_vfs/PseudoFile-class.md">PseudoFile</a>.</p>
<p>This version doesn't support watchers, should support watchers if needed.</p>

**Inheritance**

- [Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html)
- [Vnode](../package-fuchsia_vfs_vfs/Vnode-class.md)
- PseudoDir



**Implementers**

- [ComposedPseudoDir](../package-fuchsia_vfs_vfs/ComposedPseudoDir-class.md)



## Constructors

[PseudoDir](../package-fuchsia_vfs_vfs/PseudoDir/PseudoDir.md) ()

   
 


## Properties

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [addNode](../package-fuchsia_vfs_vfs/PseudoDir/addNode.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name, [Vnode](../package-fuchsia_vfs_vfs/Vnode-class.md) node) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Adds a directory entry associating the given <code>name</code> with <code>node</code>.
It is ok to add the same Vnode multiple times with different names. [...](../package-fuchsia_vfs_vfs/PseudoDir/addNode.md)  


##### [close](../package-fuchsia_vfs_vfs/PseudoDir/close.md)() void

Close this node and all of its bindings and children.   
_override_

##### [connect](../package-fuchsia_vfs_vfs/PseudoDir/connect.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) mode, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request, [[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) parentFlags = Flags.fsRights]) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Connects to this instance of <a href="../package-fuchsia_vfs_vfs/PseudoDir-class.md">PseudoDir</a> and serves
<code>fushsia.io.Directory</code> over fidl.   
_override_

##### [filterForNodeReference](../package-fuchsia_vfs_vfs/Vnode/filterForNodeReference.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Filter flags when <code>openFlagNodeReference</code> is passed.
This will maintain compatibility with c++ layer.   
_inherited_

##### [inodeNumber](../package-fuchsia_vfs_vfs/PseudoDir/inodeNumber.md)() [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Inode number as defined in io.fidl.   
_override_

##### [isEmpty](../package-fuchsia_vfs_vfs/PseudoDir/isEmpty.md)() [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

Checks if directory is empty.   


##### [listNodeNames](../package-fuchsia_vfs_vfs/PseudoDir/listNodeNames.md)() [List](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/List-class.html)&lt;[String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)>

Returns names of the the nodes present in this directory.   


##### [lookup](../package-fuchsia_vfs_vfs/PseudoDir/lookup.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name) [Vnode](../package-fuchsia_vfs_vfs/Vnode-class.md)

Looks up a node for given <code>name</code>. [...](../package-fuchsia_vfs_vfs/PseudoDir/lookup.md)  


##### [noSuchMethod](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [open](../package-fuchsia_vfs_vfs/PseudoDir/open.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) mode, [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) path, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request, [[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) parentFlags = Flags.fsRights]) void

This function is called from <code>fuchsia.io.Directory#open</code>.
This function parses path and opens correct node. [...](../package-fuchsia_vfs_vfs/PseudoDir/open.md)  
_override_

##### [removeAllNodes](../package-fuchsia_vfs_vfs/PseudoDir/removeAllNodes.md)() void

Removes all directory entries.   


##### [removeNode](../package-fuchsia_vfs_vfs/PseudoDir/removeNode.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Removes a directory entry with the given <code>name</code>. [...](../package-fuchsia_vfs_vfs/PseudoDir/removeNode.md)  


##### [sendErrorEvent](../package-fuchsia_vfs_vfs/Vnode/sendErrorEvent.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) status, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request) void

Create a error node to send onOpen event with failure status.   
_inherited_

##### [serve](../package-fuchsia_vfs_vfs/PseudoDir/serve.md)([InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request, {[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) rights: openRightReadable | openRightWritable}) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Serves this <code>request</code> directory over request channel.
Caller may specify the rights granted to the <code>request</code> connection.
If <code>rights</code> is omitted, it defaults to readable and writable.   


##### [toString](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/toString.html)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_

##### [type](../package-fuchsia_vfs_vfs/PseudoDir/type.md)() [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Should be one of [...](../package-fuchsia_vfs_vfs/PseudoDir/type.md)  
_override_


## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_





