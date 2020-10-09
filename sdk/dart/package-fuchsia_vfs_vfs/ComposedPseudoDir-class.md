
# ComposedPseudoDir class


<p>A <a href="../package-fuchsia_vfs_vfs/PseudoDir-class.md">PseudoDir</a> which will pass requests for inherited nodes to the underlying
<code>fidl_io.Directory</code>.</p>
<p>Inherited Nodes must be specified at time of creation. Any requests to open
nodes in the <code>inheritedNodes</code> list will be proxied to the provided
directory. If a request is made to a node not included in this list it will
attempt to open the node on the super class.</p>

**Inheritance**

- [Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html)
- [Vnode](../package-fuchsia_vfs_vfs/Vnode-class.md)
- [PseudoDir](../package-fuchsia_vfs_vfs/PseudoDir-class.md)
- ComposedPseudoDir






## Constructors

[ComposedPseudoDir](../package-fuchsia_vfs_vfs/ComposedPseudoDir/ComposedPseudoDir.md) ({@required dynamic directory, [List](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/List-class.html)&lt;[String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)> inheritedNodes: const []})

Constructs the <a href="../package-fuchsia_vfs_vfs/ComposedPseudoDir-class.md">ComposedPseudoDir</a> and provides a list
of <code>inheritedServices</code> to proxy to the <code>directory</code>.   
 


## Properties

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [addNode](../package-fuchsia_vfs_vfs/ComposedPseudoDir/addNode.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name, [Vnode](../package-fuchsia_vfs_vfs/Vnode-class.md) node) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Adds a directory entry associating the given <code>name</code> with <code>node</code>.
It is ok to add the same Vnode multiple times with different names. [...](../package-fuchsia_vfs_vfs/ComposedPseudoDir/addNode.md)  
_override_

##### [close](../package-fuchsia_vfs_vfs/PseudoDir/close.md)() void

Close this node and all of its bindings and children.   
_inherited_

##### [connect](../package-fuchsia_vfs_vfs/PseudoDir/connect.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) mode, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request, [[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) parentFlags = Flags.fsRights]) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Connects to this instance of <a href="../package-fuchsia_vfs_vfs/PseudoDir-class.md">PseudoDir</a> and serves
<code>fushsia.io.Directory</code> over fidl.   
_inherited_

##### [filterForNodeReference](../package-fuchsia_vfs_vfs/Vnode/filterForNodeReference.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Filter flags when <code>openFlagNodeReference</code> is passed.
This will maintain compatibility with c++ layer.   
_inherited_

##### [inodeNumber](../package-fuchsia_vfs_vfs/PseudoDir/inodeNumber.md)() [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Inode number as defined in io.fidl.   
_inherited_

##### [isEmpty](../package-fuchsia_vfs_vfs/PseudoDir/isEmpty.md)() [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

Checks if directory is empty.   
_inherited_

##### [listNodeNames](../package-fuchsia_vfs_vfs/PseudoDir/listNodeNames.md)() [List](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/List-class.html)&lt;[String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)>

Returns names of the the nodes present in this directory.   
_inherited_

##### [lookup](../package-fuchsia_vfs_vfs/PseudoDir/lookup.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name) [Vnode](../package-fuchsia_vfs_vfs/Vnode-class.md)

Looks up a node for given <code>name</code>. [...](../package-fuchsia_vfs_vfs/PseudoDir/lookup.md)  
_inherited_

##### [noSuchMethod](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [open](../package-fuchsia_vfs_vfs/ComposedPseudoDir/open.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) mode, [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) path, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request, [[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) parentFlags = Flags.fsRights]) void

This function is called from <code>fuchsia.io.Directory#open</code>.
This function parses path and opens correct node. [...](../package-fuchsia_vfs_vfs/ComposedPseudoDir/open.md)  
_override_

##### [removeAllNodes](../package-fuchsia_vfs_vfs/PseudoDir/removeAllNodes.md)() void

Removes all directory entries.   
_inherited_

##### [removeNode](../package-fuchsia_vfs_vfs/PseudoDir/removeNode.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Removes a directory entry with the given <code>name</code>. [...](../package-fuchsia_vfs_vfs/PseudoDir/removeNode.md)  
_inherited_

##### [sendErrorEvent](../package-fuchsia_vfs_vfs/Vnode/sendErrorEvent.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) status, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request) void

Create a error node to send onOpen event with failure status.   
_inherited_

##### [serve](../package-fuchsia_vfs_vfs/PseudoDir/serve.md)([InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request, {[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) rights: openRightReadable | openRightWritable}) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Serves this <code>request</code> directory over request channel.
Caller may specify the rights granted to the <code>request</code> connection.
If <code>rights</code> is omitted, it defaults to readable and writable.   
_inherited_

##### [toString](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/toString.html)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_

##### [type](../package-fuchsia_vfs_vfs/PseudoDir/type.md)() [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Should be one of [...](../package-fuchsia_vfs_vfs/PseudoDir/type.md)  
_inherited_


## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_





