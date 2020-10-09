
# PseudoFile class


<p>A <a href="../package-fuchsia_vfs_vfs/PseudoFile-class.md">PseudoFile</a> is a file-like object whose content is generated and modified
dynamically on-the-fly by invoking handler functions rather than being
directly persisted as a sequence of bytes.</p>
<p>This class is designed to allow programs to publish read-only,
or read-write properties such as configuration options, debug flags,
and dumps of internal state which may change dynamically.</p>
<p>Although <a href="../package-fuchsia_vfs_vfs/PseudoFile-class.md">PseudoFile</a> usually contain text, they can also be used for binary
data.</p>
<p>Read callback, is called when the connection to the file is opened and
pre-populates a buffer that will be used to when serving this file content
over this particular connection.</p>
<p>Write callback, if any, is called when the connection is closed if the file
content was ever modified while the connection was open.
Modifications are: <code>fuchsia.io.File#write()</code> calls or opening a file for
writing with the <code>openFlagTruncate</code> flag set.</p>

**Inheritance**

- [Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html)
- [Vnode](../package-fuchsia_vfs_vfs/Vnode-class.md)
- PseudoFile



**Implementers**

- [PseudoVmoFile](../package-fuchsia_vfs_vfs/PseudoVmoFile-class.md)
- [VmoFile](../package-fuchsia_vfs_vfs/VmoFile-class.md)



## Constructors

[PseudoFile.readOnly](../package-fuchsia_vfs_vfs/PseudoFile/PseudoFile.readOnly.md) ([ReadFn](../package-fuchsia_vfs_vfs/ReadFn.md) _readFn)

Creates a new read-only <a href="../package-fuchsia_vfs_vfs/PseudoFile-class.md">PseudoFile</a> backed by the specified read handler. [...](../package-fuchsia_vfs_vfs/PseudoFile/PseudoFile.readOnly.md)  
 

[PseudoFile.readOnlyStr](../package-fuchsia_vfs_vfs/PseudoFile/PseudoFile.readOnlyStr.md) ([ReadFnStr](../package-fuchsia_vfs_vfs/ReadFnStr.md) fn)

See <code>#readOnly()</code>.  Wraps the callback, allowing it to return a String instead of a Uint8List,
but otherwise behaves identical to <code>#readOnly()</code>.   
 

[PseudoFile.readWrite](../package-fuchsia_vfs_vfs/PseudoFile/PseudoFile.readWrite.md) ([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) _capacity, [ReadFn](../package-fuchsia_vfs_vfs/ReadFn.md) _readFn, [WriteFn](../package-fuchsia_vfs_vfs/WriteFn.md) _writeFn)

Creates new <a href="../package-fuchsia_vfs_vfs/PseudoFile-class.md">PseudoFile</a> backed by the specified read and write handlers. [...](../package-fuchsia_vfs_vfs/PseudoFile/PseudoFile.readWrite.md)  
 

[PseudoFile.readWriteStr](../package-fuchsia_vfs_vfs/PseudoFile/PseudoFile.readWriteStr.md) ([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) _capacity, [ReadFnStr](../package-fuchsia_vfs_vfs/ReadFnStr.md) rfn, [WriteFnStr](../package-fuchsia_vfs_vfs/WriteFnStr.md) wfn)

See <code>#readWrite()</code>.  Wraps the read callback, allowing it to return a <a href="https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html">String</a> instead of a
<a href="https://api.dart.dev/dev/2.11.0-190.0.dev/dart-typed_data/Uint8List-class.html">Uint8List</a>.  Wraps the write callback, only allowing valid UTF-8 content to be written into
the file.  Written bytes are converted into a string instance, and the passed to the handler.
In every other aspect behaves just like <code>#readWrite()</code>.   
 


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
_override_

##### [connect](../package-fuchsia_vfs_vfs/PseudoFile/connect.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) mode, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) request, [[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) parentFlags = Flags.fsRights]) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Connects to this instance of <a href="../package-fuchsia_vfs_vfs/PseudoFile-class.md">PseudoFile</a> and serves <code>fushsia.io.File</code> over fidl.   
_override_

##### [describe](../package-fuchsia_vfs_vfs/PseudoFile/describe.md)() dynamic

Return the description of this file.
This function may return null if describing the node fails. In that case, the connection should be closed.   


##### [filterForNodeReference](../package-fuchsia_vfs_vfs/Vnode/filterForNodeReference.md)([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags) [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Filter flags when <code>openFlagNodeReference</code> is passed.
This will maintain compatibility with c++ layer.   
_inherited_

##### [inodeNumber](../package-fuchsia_vfs_vfs/PseudoFile/inodeNumber.md)() [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Inode number as defined in io.fidl.   
_override_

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
_override_


## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_





