<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.io

<h1>Library Overview</h1>


## **PROTOCOLS**

## AdvisoryLocking {#AdvisoryLocking}
*Defined in [fuchsia.io/locking.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/locking.fidl;l=20)*

<p>Advisory locking protocol.</p>
<p>This protocol is intended to be composed into the |File| protocol to
provide support for advisory locking.</p>
<p>Advisory locks are purely advisory. They do not prevent actual read or
write operations from occurring on the file, either through this
connection or through other connections.</p>
<p>These primitives are designed to support the flock() and fcntl(),
specifically F_SETLK, F_SETLKW, and F_GETLK, functionality that code
running on Fuchsia expects from other operating systems.</p>


### AdvisoryLock {#AdvisoryLocking.AdvisoryLock}

<p>Acquires an advisory lock on the underlying file.</p>
<p>The lock lasts until either this connection is closed or
this method is called with |AdvisoryLockType.UNLOCK| to release the lock
explicitly.</p>
<p>Advisory locks are purely advisory. They do not prevent actual read or
write operations from occurring on the file, either through this
connection or through other connections.</p>
<p>This method requires the following rights:</p>
<ul>
<li><a class='link' href='#Rights.READ_BYTES'>Rights.READ_BYTES</a> if <code>request.type</code> is <a class='link' href='#AdvisoryLockType.READ'>AdvisoryLockType.READ</a>.</li>
<li><a class='link' href='#Rights.WRITE_BYTES'>Rights.WRITE_BYTES</a> if <code>request.type</code> is
<a class='link' href='#AdvisoryLockType.WRITE'>AdvisoryLockType.WRITE</a>.</li>
</ul>
<h1>Errors</h1>
<ul>
<li><code>ZX_ERR_BAD_STATE</code> The specified type of lock cannot be acquired. For
example, another connection might hold a conflicting lock type.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code> This file does not support advisory locking.</li>
<li><code>ZX_ERR_ACCESS_DENIED</code> This connection does not have sufficient rights
to acquire the given type of lock.</li>
</ul>


#### Request {#AdvisoryLocking.AdvisoryLock_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#AdvisoryLockRequest'>AdvisoryLockRequest</a></code>
            </td>
        </tr></table>


#### Response {#AdvisoryLocking.AdvisoryLock_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AdvisoryLocking_AdvisoryLock_Result'>AdvisoryLocking_AdvisoryLock_Result</a></code>
            </td>
        </tr></table>

## Directory {#Directory}
*Defined in [fuchsia.io/directory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=177)*



### AddInotifyFilter {#Directory.AddInotifyFilter}

<p>Adds a new inotify filter for an object relative to this directory object.</p>
<ul>
<li>
<p>'filter` is a mask of different inotify events that need to be watched by the server
for a specific file/directory.</p>
</li>
<li>
<p><code>path</code> may contain multiple segments, separated by &quot;/&quot; characters,
and should never be empty; i.e., &quot;&quot; is an invalid path. Paths should not contain
a leading &quot;/&quot;.</p>
</li>
</ul>
<p>+<code>watch_descriptor</code> is client assigned value to identify a filter.
Server shouldn't trust the client-assigned watch_descriptor. They should just send it
back to the client in the socket.
This value is not used by server, but it is returned back as part of InotifyEvent,
to help the client correlate filter with events on this filter.</p>
<ul>
<li><code>socket</code> is shared between different filter objects i.e every new filter will
have a different server end of the socket and there will be a single client end per
inotify instance on inotify init.</li>
</ul>


#### Request {#Directory.AddInotifyFilter_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code><a class='link' href='#Path'>Path</a></code>
            </td>
        </tr><tr>
            <td><code>filter</code></td>
            <td>
                <code><a class='link' href='#InotifyWatchMask'>InotifyWatchMask</a></code>
            </td>
        </tr><tr>
            <td><code>watch_descriptor</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>


#### Response {#Directory.AddInotifyFilter_Response}
&lt;EMPTY&gt;

### AdvisoryLock {#Directory.AdvisoryLock}

<p>Acquires an advisory lock on the underlying file.</p>
<p>The lock lasts until either this connection is closed or
this method is called with |AdvisoryLockType.UNLOCK| to release the lock
explicitly.</p>
<p>Advisory locks are purely advisory. They do not prevent actual read or
write operations from occurring on the file, either through this
connection or through other connections.</p>
<p>This method requires the following rights:</p>
<ul>
<li><a class='link' href='#Rights.READ_BYTES'>Rights.READ_BYTES</a> if <code>request.type</code> is <a class='link' href='#AdvisoryLockType.READ'>AdvisoryLockType.READ</a>.</li>
<li><a class='link' href='#Rights.WRITE_BYTES'>Rights.WRITE_BYTES</a> if <code>request.type</code> is
<a class='link' href='#AdvisoryLockType.WRITE'>AdvisoryLockType.WRITE</a>.</li>
</ul>
<h1>Errors</h1>
<ul>
<li><code>ZX_ERR_BAD_STATE</code> The specified type of lock cannot be acquired. For
example, another connection might hold a conflicting lock type.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code> This file does not support advisory locking.</li>
<li><code>ZX_ERR_ACCESS_DENIED</code> This connection does not have sufficient rights
to acquire the given type of lock.</li>
</ul>


#### Request {#Directory.AdvisoryLock_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#AdvisoryLockRequest'>AdvisoryLockRequest</a></code>
            </td>
        </tr></table>


#### Response {#Directory.AdvisoryLock_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AdvisoryLocking_AdvisoryLock_Result'>AdvisoryLocking_AdvisoryLock_Result</a></code>
            </td>
        </tr></table>

### Clone {#Directory.Clone}

<p>Create another connection to the same remote object.</p>
<p><code>flags</code> may be any of:</p>
<ul>
<li><code>OPEN_RIGHT_*</code></li>
<li><code>OPEN_FLAG_APPEND</code></li>
<li><code>OPEN_FLAG_NO_REMOTE</code></li>
<li><code>OPEN_FLAG_DESCRIBE</code></li>
<li><code>CLONE_FLAG_SAME_RIGHTS</code></li>
</ul>
<p>All other flags are ignored.</p>
<p>The <code>OPEN_RIGHT_*</code> bits in <code>flags</code> request corresponding rights over the resulting
cloned object.
The cloned object must have rights less than or equal to the original object, otherwise
returns <code>ZX_ERR_ACCESS_DENIED</code>.
Alternatively, pass <code>CLONE_FLAG_SAME_RIGHTS</code> to inherit the rights on the source connection.
It is invalid to pass any of the <code>OPEN_RIGHT_*</code> flags together with
<code>CLONE_FLAG_SAME_RIGHTS</code>.</p>


#### Request {#Directory.Clone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>object</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Node'>Node</a>&gt;</code>
            </td>
        </tr></table>



### Close {#Directory.Close}

<p>Terminates connection with object.</p>
<p>This method does not require any rights.</p>


#### Request {#Directory.Close_Request}
&lt;EMPTY&gt;


#### Response {#Directory.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Close2 {#Directory.Close2}

<p>Terminates the connection to the node.</p>
<p>After calling <code>Close</code>, the client must not send any other requests.
The result of <code>Close</code> arrives as an epitaph, where the channel is closed
by the server upon processing this operation.</p>
<p>Closing the client end of the channel should be semantically equivalent
to calling <code>Close</code> without monitoring the status epitaph.</p>
<p>This method does not require any rights.</p>


#### Request {#Directory.Close2_Request}
&lt;EMPTY&gt;


#### Response {#Directory.Close2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Close2_Result'>Node2_Close2_Result</a></code>
            </td>
        </tr></table>

### Describe {#Directory.Describe}

<p>Returns extra information about the type of the object.
If the <code>Describe</code> operation fails, the connection is closed.</p>
<p>This method does not require any rights.</p>


#### Request {#Directory.Describe_Request}
&lt;EMPTY&gt;


#### Response {#Directory.Describe_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#NodeInfo'>NodeInfo</a></code>
            </td>
        </tr></table>

### Describe2 {#Directory.Describe2}

<p>Returns extra connection information and auxiliary handles.</p>
<ul>
<li><code>query</code> specifies the fields in <code>ConnectionInfo</code> that the caller is
interested in.</li>
</ul>
<ul>
<li><code>info</code> see <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.</li>
</ul>
<p>When all known bits in <code>query</code> are set, the return value matches
the one from <a class='link' href='#OnConnectionInfo'>OnConnectionInfo</a>, as if the caller requested that event
using <a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>.</p>
<p>If the <code>Describe</code> operation fails, the connection is closed with the
associated error.</p>
<p>This method does not require any rights.</p>


#### Request {#Directory.Describe2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfoQuery'>ConnectionInfoQuery</a></code>
            </td>
        </tr></table>


#### Response {#Directory.Describe2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### Enumerate {#Directory.Enumerate}

<p>Initiates a directory listing operation over the input channel,
starting at seek offset 0.</p>
<p>This method requires the <a class='link' href='#Rights.ENUMERATE'>Rights.ENUMERATE</a> right. If this right is
absent, <code>iterator</code> will be closed with a <code>ZX_ERR_ACCESS_DENIED</code> epitaph.</p>


#### Request {#Directory.Enumerate_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#DirectoryEnumerateOptions'>DirectoryEnumerateOptions</a></code>
            </td>
        </tr><tr>
            <td><code>iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#DirectoryIterator'>DirectoryIterator</a>&gt;</code>
            </td>
        </tr></table>



### GetAttr {#Directory.GetAttr}

<p>Acquires information about the node.</p>
<p>This method does not require any rights.</p>


#### Request {#Directory.GetAttr_Request}
&lt;EMPTY&gt;


#### Response {#Directory.GetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes'>NodeAttributes</a></code>
            </td>
        </tr></table>

### GetAttributes {#Directory.GetAttributes}

<p>Acquires information about the node.</p>
<p>The attributes of a node should be stable, independent of the
specific protocol used to access it.</p>
<ul>
<li><code>query</code> a bit-mask specifying which attributes to fetch. The server
should not return more than necessary.</li>
</ul>
<ul>
<li><code>attributes</code> the returned attributes.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.GET_ATTRIBUTES'>Rights.GET_ATTRIBUTES</a> right.</p>


#### Request {#Directory.GetAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#NodeAttributesQuery'>NodeAttributesQuery</a></code>
            </td>
        </tr></table>


#### Response {#Directory.GetAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetAttributes_Result'>Node2_GetAttributes_Result</a></code>
            </td>
        </tr></table>

### GetToken {#Directory.GetToken}

<p>Acquires a token to a Directory which can be used to identify
access to it at a later point in time.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#Directory.GetToken_Request}
&lt;EMPTY&gt;


#### Response {#Directory.GetToken_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>token</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
        </tr></table>

### GetToken2 {#Directory.GetToken2}

<p>Acquires a token which can be used to identify this connection at
a later point in time.</p>
<p>This method does not require any rights. Note that the token identifies
the connection, hence carries the rights information on this connection.</p>


#### Request {#Directory.GetToken2_Request}
&lt;EMPTY&gt;


#### Response {#Directory.GetToken2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetToken2_Result'>Node2_GetToken2_Result</a></code>
            </td>
        </tr></table>

### IoToIo2Placeholder {#Directory.IoToIo2Placeholder}

<p>This message should never be sent or received.</p>
<p>This declaration exists to let keep the Rust bindings compiling as we add and remove
transitional elements from the fuchsia.io protocols. Without this declaration, the
users of the Rust bindings fail to compile when there aren't any transitional protocol
elements.</p>
<p><b>DEPRECATED </b></p>

#### Request {#Directory.IoToIo2Placeholder_Request}
&lt;EMPTY&gt;



### Link {#Directory.Link}

<p>Creates a link to an object named src by the name dst, within a directory represented by
token.</p>
<p><code>src</code> must be a resolved object name. Including &quot;/&quot; in the string will
return <code>ZX_ERR_INVALID_ARGS</code>.</p>
<p><code>dst</code> must be a resolved object name. Including &quot;/&quot; in the string will
return <code>ZX_ERR_INVALID_ARGS</code>.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#Directory.Link_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>src</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr><tr>
            <td><code>dst_parent_token</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
        </tr><tr>
            <td><code>dst</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr></table>


#### Response {#Directory.Link_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Link2 {#Directory.Link2}

<p>Creates a link to a node named <code>src</code> by the name <code>dst</code>,
in a directory represented by <code>dst_parent_token</code>.</p>
<p>Directories cannot be linked, to prevent reference cycles.</p>
<p><code>src</code> and <code>dst</code> must be valid node names.
See <a class='link' href='#Name'>Name</a> for what constitutes a valid name.</p>
<p>This method requires the following rights on both the current
connection, and the connection identified by <code>dst_parent_token</code>:</p>
<ul>
<li>
<p><a class='link' href='#Rights.ENUMERATE'>Rights.ENUMERATE</a></p>
</li>
<li>
<p><a class='link' href='#Rights.MODIFY_DIRECTORY'>Rights.MODIFY_DIRECTORY</a></p>
</li>
<li>
<p>error <code>ZX_ERR_INVALID_ARGS</code> if <code>src</code> or <code>dst</code> is invalid.</p>
</li>
<li>
<p>error <code>ZX_ERR_INVALID_ARGS</code> if <code>src</code> is a directory.</p>
</li>
</ul>


#### Request {#Directory.Link2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>src</code></td>
            <td>
                <code><a class='link' href='#Name'>Name</a></code>
            </td>
        </tr><tr>
            <td><code>dst_parent_token</code></td>
            <td>
                <code><a class='link' href='#Token'>Token</a></code>
            </td>
        </tr><tr>
            <td><code>dst</code></td>
            <td>
                <code><a class='link' href='#Name'>Name</a></code>
            </td>
        </tr></table>


#### Response {#Directory.Link2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Directory2_Link2_Result'>Directory2_Link2_Result</a></code>
            </td>
        </tr></table>

### NodeGetFlags {#Directory.NodeGetFlags}

<p>Acquires the <code>Directory.Open</code> rights and flags used to access this file.</p>
<p>This method does not require any rights.
This method has the same functionality as GetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#Directory.NodeGetFlags_Request}
&lt;EMPTY&gt;


#### Response {#Directory.NodeGetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### NodeSetFlags {#Directory.NodeSetFlags}

<p>Changes the <code>Directory.Open</code> flags used to access the file.
Supported flags which can be turned on / off:</p>
<ul>
<li><code>OPEN_FLAG_APPEND</code></li>
</ul>
<p>This method does not require any rights.
This method has the same functionality as SetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#Directory.NodeSetFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Directory.NodeSetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### OnConnectionInfo {#Directory.OnConnectionInfo}

<p>An event produced eagerly by the server if requested by
<a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>. This event will be the
first message from the server, and is sent exactly once.</p>
<ul>
<li><code>info</code> See <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.
All members should be present.</li>
</ul>
<p>Different from <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OnOpen'>OnOpen</a>, an error during open/reopen is
always manifested as an epitaph.</p>




#### Response {#Directory.OnConnectionInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### OnOpen {#Directory.OnOpen}

<p>An event produced eagerly by a FIDL server if requested by <code>OPEN_FLAG_DESCRIBE</code>.</p>
<p>Indicates the success or failure of the open operation, and optionally describes the
object. If the status is <code>ZX_OK</code>, <code>info</code> contains descriptive information about the object
(the same as would be returned by <code>Describe</code>).</p>




#### Response {#Directory.OnOpen_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#NodeInfo'>NodeInfo</a>?</code>
            </td>
        </tr></table>

### Open {#Directory.Open}

<p>Opens a new object relative to this directory object.</p>
<p><code>path</code> may contain multiple segments, separated by &quot;/&quot; characters, and should never be
empty; i.e. &quot;&quot; is an invalid path. A trailing slash implies OPEN_FLAG_DIRECTORY. Components
must not be empty (i.e. &quot;foo//bar&quot; is invalid). &quot;..&quot; is disallowed anywhere in the path. &quot;.&quot;
is only allowed if the path is exactly &quot;.&quot;, but not otherwise. A leading '/' is allowed (and
is treated the same way as if not present, i.e. &quot;/foo/bar' and &quot;foo/bar&quot; are the same).</p>
<p><code>flags</code> may be any of the <code>OPEN_FLAG_*</code> and <code>OPEN_RIGHT_*</code> values, bitwise ORed together.
The <code>OPEN_FLAG_DESCRIBE</code> flag may cause an <code>OnOpen</code> event to be transmitted
on the <code>object</code> handle, indicating the type of object opened.</p>
<p>If an unknown value is sent for flags the connection should be closed.</p>
<p><code>OPEN_RIGHT_*</code> flags provided in <code>flags</code> will restrict access rights on
the <code>object</code> channel which will be connected to the opened entity.</p>
<p>Rights are never increased. When you open a nested entity within a directory, you may only
request the same rights as what the directory connection already has, or a subset of those.
Exceeding those rights causes an access denied error to be transmitted in the
<code>OnOpen</code> event if applicable, and the <code>object</code> connection closed.</p>
<p><code>mode</code> is only used if an object is created and indicates the type of object to be
created. An unsupported mode will cause the connection to be closed.
The mode type, if set, must always be consistent with the OPEN_FLAG_DIRECTORY and
OPEN_FLAG_NOT_DIRECTORY flags, even if an object is not being created. If an object is not
being created, <code>mode</code> is otherwise ignored. If an object is being created and the mode
type is not set, a directory will be created if OPEN_FLAG_DIRECTORY is set (explicitly or
implicitly), or otherwise a server chosen object type.</p>


#### Request {#Directory.Open_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>mode</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>path</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr><tr>
            <td><code>object</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Node'>Node</a>&gt;</code>
            </td>
        </tr></table>



### Open2 {#Directory.Open2}

<p>Opens or creates a new node relative to this directory node.</p>
<ul>
<li><code>path</code> identifies the node to open.
If <code>path</code> contains multiple segments, then the directory is traversed,
one segment at a time, relative to the directory represented by this
connection.
See <a class='link' href='#Path'>Path</a> for what constitutes a valid path.
To open another connection to the current directory, use
<a class='link' href='#Node2.Reopen'>Node2.Reopen</a> instead.</li>
<li><code>mode</code> controls whether to open existing/create new etc.</li>
<li><code>options</code> additional options applicable to both <code>Open</code> and <code>Reopen</code>,
including negotiating protocol and restricting rights.
See <a class='link' href='#ConnectionOptions'>ConnectionOptions</a>.</li>
<li><code>object_request</code> is the server end of a channel created for the new
connection. The caller may proceed to send messages on the
corresponding client end right away.</li>
</ul>
<p>This method requires the following rights on the current connection:</p>
<ul>
<li><a class='link' href='#Rights.ENUMERATE'>Rights.ENUMERATE</a></li>
<li><a class='link' href='#Rights.TRAVERSE'>Rights.TRAVERSE</a></li>
</ul>
<p>Errors are presented as an epitaph on the <code>object_request</code> channel.</p>
<ul>
<li>error <code>ZX_ERR_ACCESS_DENIED</code> if the requested rights exceeds
what is allowed.</li>
<li>error <code>ZX_ERR_BAD_PATH</code> if <code>path</code> is invalid.</li>
</ul>


#### Request {#Directory.Open2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code><a class='link' href='#Path'>Path</a></code>
            </td>
        </tr><tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#OpenMode'>OpenMode</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr><tr>
            <td><code>object_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### QueryFilesystem {#Directory.QueryFilesystem}

<p>Query the filesystem for filesystem-specific information.</p>


#### Request {#Directory.QueryFilesystem_Request}
&lt;EMPTY&gt;


#### Response {#Directory.QueryFilesystem_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#FilesystemInfo'>FilesystemInfo</a>?</code>
            </td>
        </tr></table>

### ReadDirents {#Directory.ReadDirents}

<p>Reads a collection of variably sized dirents into a buffer.
The number of dirents in a directory may be very large: akin to
calling read multiple times on a file, directories have a seek
offset which is updated on subsequent calls to ReadDirents.
Each call to ReadDirents will only return whole dirent structures,
they will not get split across ReadDirent calls.</p>
<p>These dirents are of the form:</p>
<pre><code>struct dirent {
  // Describes the inode of the entry.
  uint64 ino;
  // Describes the length of the dirent name in bytes.
  uint8 size;
  // Describes the type of the entry. Aligned with the
  // POSIX d_type values. Use `DIRENT_TYPE_*` constants.
  uint8 type;
  // Unterminated name of entry.
  char name[0];
}
</code></pre>
<p>This method does not require any rights, since one could always probe for
directory contents by triggering name conflicts during file creation.</p>


#### Request {#Directory.ReadDirents_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>max_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Directory.ReadDirents_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>dirents</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr></table>

### Rename {#Directory.Rename}

<p>Renames a node named <code>src</code> to the name <code>dst</code>, in a directory represented
by <code>dst_parent_token</code>.</p>
<p><code>src</code> and <code>dst</code> must be valid node names.
See <a class='link' href='#Name'>Name</a> for what constitutes a valid name.</p>
<p>This method requires the following rights on both the current
connection, and the connection identified by <code>dst_parent_token</code>:</p>
<ul>
<li>
<p><a class='link' href='#Rights.ENUMERATE'>Rights.ENUMERATE</a></p>
</li>
<li>
<p><a class='link' href='#Rights.MODIFY_DIRECTORY'>Rights.MODIFY_DIRECTORY</a></p>
</li>
<li>
<p>error <code>ZX_ERR_INVALID_ARGS</code> if <code>src</code> or <code>dst</code> is invalid.</p>
</li>
</ul>


#### Request {#Directory.Rename_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>src</code></td>
            <td>
                <code><a class='link' href='#Name'>Name</a></code>
            </td>
        </tr><tr>
            <td><code>dst_parent_token</code></td>
            <td>
                <code><a class='link' href='#Token'>Token</a></code>
            </td>
        </tr><tr>
            <td><code>dst</code></td>
            <td>
                <code><a class='link' href='#Name'>Name</a></code>
            </td>
        </tr></table>


#### Response {#Directory.Rename_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Directory2_Rename_Result'>Directory2_Rename_Result</a></code>
            </td>
        </tr></table>

### Reopen {#Directory.Reopen}

<p>Creates another connection to the same node.</p>
<ul>
<li><code>options</code> options applicable to both <code>Open</code> and <code>Reopen</code>,
including negotiating protocol and restricting rights.
See <a class='link' href='#ConnectionOptions'>ConnectionOptions</a>.</li>
<li><code>object_request</code> is the server end of a channel created for the new
connection. The caller may proceed to send messages on the
corresponding client end right away.</li>
</ul>
<p>For files, the cloned connection and the original connection have
independent seek offsets.</p>


#### Request {#Directory.Reopen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr><tr>
            <td><code>object_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### Rewind {#Directory.Rewind}

<p>Resets the directory seek offset.</p>
<p>This method does not require any rights, similar to ReadDirents.</p>


#### Request {#Directory.Rewind_Request}
&lt;EMPTY&gt;


#### Response {#Directory.Rewind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetAttr {#Directory.SetAttr}

<p>Updates information about the node.
<code>flags</code> may be any of <code>NODE_ATTRIBUTE_FLAG_*</code>.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#Directory.SetAttr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes'>NodeAttributes</a></code>
            </td>
        </tr></table>


#### Response {#Directory.SetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Sync {#Directory.Sync}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method does not require any rights.</p>


#### Request {#Directory.Sync_Request}
&lt;EMPTY&gt;


#### Response {#Directory.Sync_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Sync2 {#Directory.Sync2}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method will return when the filesystem server has flushed the
relevant updates to the underlying media, but does not guarantee the
underlying media has persisted the information, nor that any information
is committed to hardware. Clients may use <code>Sync</code> to ensure ordering
between operations.</p>
<p>This method does not require any rights.</p>


#### Request {#Directory.Sync2_Request}
&lt;EMPTY&gt;


#### Response {#Directory.Sync2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Sync2_Result'>Node2_Sync2_Result</a></code>
            </td>
        </tr></table>

### Unlink {#Directory.Unlink}

<p>Removes a child node from the this directory's list of entries.</p>
<p>Note: this does not guarantee that the underlying object is destroyed.
Although the link will be removed from the containing directory,
objects with multiple references (such as files which are still open)
will not actually be destroyed until all references are closed.</p>
<ul>
<li>error <code>ZX_ERR_ACCESS_DENIED</code> if the connection does not have
<a class='link' href='#Rights.WRITE_BYTES'>Rights.WRITE_BYTES</a>.</li>
<li>error <code>ZX_ERR_NOT_SUPPORTED</code> if the underlying filesystem does not
support writing.</li>
<li>error <code>ZX_ERR_BAD_PATH</code> if <code>name</code> is invalid.</li>
<li>error <code>ZX_ERR_NOT_EMPTY</code> if <code>name</code> refers to a non-empty directory.</li>
<li>error <code>ZX_ERR_UNAVAILABLE</code> if <code>name</code> refers to a mount point,
containing a remote channel.</li>
<li>error <code>ZX_ERR_NOT_DIR</code> if the options requested a directory but something other than a
directory was found.</li>
</ul>
<p>Other errors may be returned for filesystem-specific reasons.</p>
<p>This method requires the following rights:</p>
<ul>
<li><a class='link' href='#Rights.ENUMERATE'>Rights.ENUMERATE</a></li>
<li><a class='link' href='#Rights.MODIFY_DIRECTORY'>Rights.MODIFY_DIRECTORY</a></li>
</ul>


#### Request {#Directory.Unlink_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#Name'>Name</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#UnlinkOptions'>UnlinkOptions</a></code>
            </td>
        </tr></table>


#### Response {#Directory.Unlink_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Directory2_Unlink_Result'>Directory2_Unlink_Result</a></code>
            </td>
        </tr></table>

### UpdateAttributes {#Directory.UpdateAttributes}

<p>Updates information about the node.</p>
<ul>
<li><code>attributes</code> the presence of a table field in <code>attributes</code> indicates
the intent to update the corresponding attribute.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.UPDATE_ATTRIBUTES'>Rights.UPDATE_ATTRIBUTES</a> right.</p>


#### Request {#Directory.UpdateAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes2'>NodeAttributes2</a></code>
            </td>
        </tr></table>


#### Response {#Directory.UpdateAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_UpdateAttributes_Result'>Node2_UpdateAttributes_Result</a></code>
            </td>
        </tr></table>

### Watch {#Directory.Watch}

<p>Watches a directory, receiving events of added messages on the
watcher request channel.</p>
<p>The <code>watcher</code> handle will send messages of the form:</p>
<pre><code>struct {
  uint8 event;
  uint8 len;
  char name[];
};
</code></pre>
<p>Where names are NOT null-terminated.</p>
<p>This API is unstable; in the future, watcher will be a <code>DirectoryWatcher</code> client.</p>
<p>Mask specifies a bitmask of events to observe.
Options must be zero; it is reserved.</p>
<p>This method does not require any rights, similar to ReadDirents.</p>


#### Request {#Directory.Watch_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mask</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>watcher</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#Directory.Watch_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Watch2 {#Directory.Watch2}

<p>Watches a directory, monitoring events for children being added or
removed on the server end of the <code>watcher</code> channel.</p>
<p>Mask specifies a bit mask of events to observe.</p>
<p>This method requires the <a class='link' href='#Rights.ENUMERATE'>Rights.ENUMERATE</a> right. If this right is
absent, <code>watcher</code> will be closed with a <code>ZX_ERR_ACCESS_DENIED</code> epitaph.</p>


#### Request {#Directory.Watch2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mask</code></td>
            <td>
                <code><a class='link' href='#DirectoryWatchMask'>DirectoryWatchMask</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#DirectoryWatchOptions'>DirectoryWatchOptions</a></code>
            </td>
        </tr><tr>
            <td><code>watcher</code></td>
            <td>
                <code>request&lt;<a class='link' href='#DirectoryWatcher2'>DirectoryWatcher2</a>&gt;</code>
            </td>
        </tr></table>



## Directory1 {#Directory1}
*Defined in [fuchsia.io/directory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=183)*

<p>Directory defines a node which is capable of containing other Objects.</p>


### Clone {#Directory1.Clone}

<p>Create another connection to the same remote object.</p>
<p><code>flags</code> may be any of:</p>
<ul>
<li><code>OPEN_RIGHT_*</code></li>
<li><code>OPEN_FLAG_APPEND</code></li>
<li><code>OPEN_FLAG_NO_REMOTE</code></li>
<li><code>OPEN_FLAG_DESCRIBE</code></li>
<li><code>CLONE_FLAG_SAME_RIGHTS</code></li>
</ul>
<p>All other flags are ignored.</p>
<p>The <code>OPEN_RIGHT_*</code> bits in <code>flags</code> request corresponding rights over the resulting
cloned object.
The cloned object must have rights less than or equal to the original object, otherwise
returns <code>ZX_ERR_ACCESS_DENIED</code>.
Alternatively, pass <code>CLONE_FLAG_SAME_RIGHTS</code> to inherit the rights on the source connection.
It is invalid to pass any of the <code>OPEN_RIGHT_*</code> flags together with
<code>CLONE_FLAG_SAME_RIGHTS</code>.</p>


#### Request {#Directory1.Clone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>object</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Node'>Node</a>&gt;</code>
            </td>
        </tr></table>



### Close {#Directory1.Close}

<p>Terminates connection with object.</p>
<p>This method does not require any rights.</p>


#### Request {#Directory1.Close_Request}
&lt;EMPTY&gt;


#### Response {#Directory1.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Close2 {#Directory1.Close2}

<p>Terminates the connection to the node.</p>
<p>After calling <code>Close</code>, the client must not send any other requests.
The result of <code>Close</code> arrives as an epitaph, where the channel is closed
by the server upon processing this operation.</p>
<p>Closing the client end of the channel should be semantically equivalent
to calling <code>Close</code> without monitoring the status epitaph.</p>
<p>This method does not require any rights.</p>


#### Request {#Directory1.Close2_Request}
&lt;EMPTY&gt;


#### Response {#Directory1.Close2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Close2_Result'>Node2_Close2_Result</a></code>
            </td>
        </tr></table>

### Describe {#Directory1.Describe}

<p>Returns extra information about the type of the object.
If the <code>Describe</code> operation fails, the connection is closed.</p>
<p>This method does not require any rights.</p>


#### Request {#Directory1.Describe_Request}
&lt;EMPTY&gt;


#### Response {#Directory1.Describe_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#NodeInfo'>NodeInfo</a></code>
            </td>
        </tr></table>

### Describe2 {#Directory1.Describe2}

<p>Returns extra connection information and auxiliary handles.</p>
<ul>
<li><code>query</code> specifies the fields in <code>ConnectionInfo</code> that the caller is
interested in.</li>
</ul>
<ul>
<li><code>info</code> see <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.</li>
</ul>
<p>When all known bits in <code>query</code> are set, the return value matches
the one from <a class='link' href='#OnConnectionInfo'>OnConnectionInfo</a>, as if the caller requested that event
using <a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>.</p>
<p>If the <code>Describe</code> operation fails, the connection is closed with the
associated error.</p>
<p>This method does not require any rights.</p>


#### Request {#Directory1.Describe2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfoQuery'>ConnectionInfoQuery</a></code>
            </td>
        </tr></table>


#### Response {#Directory1.Describe2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### GetAttr {#Directory1.GetAttr}

<p>Acquires information about the node.</p>
<p>This method does not require any rights.</p>


#### Request {#Directory1.GetAttr_Request}
&lt;EMPTY&gt;


#### Response {#Directory1.GetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes'>NodeAttributes</a></code>
            </td>
        </tr></table>

### GetAttributes {#Directory1.GetAttributes}

<p>Acquires information about the node.</p>
<p>The attributes of a node should be stable, independent of the
specific protocol used to access it.</p>
<ul>
<li><code>query</code> a bit-mask specifying which attributes to fetch. The server
should not return more than necessary.</li>
</ul>
<ul>
<li><code>attributes</code> the returned attributes.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.GET_ATTRIBUTES'>Rights.GET_ATTRIBUTES</a> right.</p>


#### Request {#Directory1.GetAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#NodeAttributesQuery'>NodeAttributesQuery</a></code>
            </td>
        </tr></table>


#### Response {#Directory1.GetAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetAttributes_Result'>Node2_GetAttributes_Result</a></code>
            </td>
        </tr></table>

### GetToken {#Directory1.GetToken}

<p>Acquires a token to a Directory which can be used to identify
access to it at a later point in time.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#Directory1.GetToken_Request}
&lt;EMPTY&gt;


#### Response {#Directory1.GetToken_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>token</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
        </tr></table>

### GetToken2 {#Directory1.GetToken2}

<p>Acquires a token which can be used to identify this connection at
a later point in time.</p>
<p>This method does not require any rights. Note that the token identifies
the connection, hence carries the rights information on this connection.</p>


#### Request {#Directory1.GetToken2_Request}
&lt;EMPTY&gt;


#### Response {#Directory1.GetToken2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetToken2_Result'>Node2_GetToken2_Result</a></code>
            </td>
        </tr></table>

### IoToIo2Placeholder {#Directory1.IoToIo2Placeholder}

<p>This message should never be sent or received.</p>
<p>This declaration exists to let keep the Rust bindings compiling as we add and remove
transitional elements from the fuchsia.io protocols. Without this declaration, the
users of the Rust bindings fail to compile when there aren't any transitional protocol
elements.</p>
<p><b>DEPRECATED </b></p>

#### Request {#Directory1.IoToIo2Placeholder_Request}
&lt;EMPTY&gt;



### Link {#Directory1.Link}

<p>Creates a link to an object named src by the name dst, within a directory represented by
token.</p>
<p><code>src</code> must be a resolved object name. Including &quot;/&quot; in the string will
return <code>ZX_ERR_INVALID_ARGS</code>.</p>
<p><code>dst</code> must be a resolved object name. Including &quot;/&quot; in the string will
return <code>ZX_ERR_INVALID_ARGS</code>.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#Directory1.Link_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>src</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr><tr>
            <td><code>dst_parent_token</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
        </tr><tr>
            <td><code>dst</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr></table>


#### Response {#Directory1.Link_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### NodeGetFlags {#Directory1.NodeGetFlags}

<p>Acquires the <code>Directory.Open</code> rights and flags used to access this file.</p>
<p>This method does not require any rights.
This method has the same functionality as GetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#Directory1.NodeGetFlags_Request}
&lt;EMPTY&gt;


#### Response {#Directory1.NodeGetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### NodeSetFlags {#Directory1.NodeSetFlags}

<p>Changes the <code>Directory.Open</code> flags used to access the file.
Supported flags which can be turned on / off:</p>
<ul>
<li><code>OPEN_FLAG_APPEND</code></li>
</ul>
<p>This method does not require any rights.
This method has the same functionality as SetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#Directory1.NodeSetFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Directory1.NodeSetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### OnConnectionInfo {#Directory1.OnConnectionInfo}

<p>An event produced eagerly by the server if requested by
<a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>. This event will be the
first message from the server, and is sent exactly once.</p>
<ul>
<li><code>info</code> See <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.
All members should be present.</li>
</ul>
<p>Different from <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OnOpen'>OnOpen</a>, an error during open/reopen is
always manifested as an epitaph.</p>




#### Response {#Directory1.OnConnectionInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### OnOpen {#Directory1.OnOpen}

<p>An event produced eagerly by a FIDL server if requested by <code>OPEN_FLAG_DESCRIBE</code>.</p>
<p>Indicates the success or failure of the open operation, and optionally describes the
object. If the status is <code>ZX_OK</code>, <code>info</code> contains descriptive information about the object
(the same as would be returned by <code>Describe</code>).</p>




#### Response {#Directory1.OnOpen_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#NodeInfo'>NodeInfo</a>?</code>
            </td>
        </tr></table>

### Open {#Directory1.Open}

<p>Opens a new object relative to this directory object.</p>
<p><code>path</code> may contain multiple segments, separated by &quot;/&quot; characters, and should never be
empty; i.e. &quot;&quot; is an invalid path. A trailing slash implies OPEN_FLAG_DIRECTORY. Components
must not be empty (i.e. &quot;foo//bar&quot; is invalid). &quot;..&quot; is disallowed anywhere in the path. &quot;.&quot;
is only allowed if the path is exactly &quot;.&quot;, but not otherwise. A leading '/' is allowed (and
is treated the same way as if not present, i.e. &quot;/foo/bar' and &quot;foo/bar&quot; are the same).</p>
<p><code>flags</code> may be any of the <code>OPEN_FLAG_*</code> and <code>OPEN_RIGHT_*</code> values, bitwise ORed together.
The <code>OPEN_FLAG_DESCRIBE</code> flag may cause an <code>OnOpen</code> event to be transmitted
on the <code>object</code> handle, indicating the type of object opened.</p>
<p>If an unknown value is sent for flags the connection should be closed.</p>
<p><code>OPEN_RIGHT_*</code> flags provided in <code>flags</code> will restrict access rights on
the <code>object</code> channel which will be connected to the opened entity.</p>
<p>Rights are never increased. When you open a nested entity within a directory, you may only
request the same rights as what the directory connection already has, or a subset of those.
Exceeding those rights causes an access denied error to be transmitted in the
<code>OnOpen</code> event if applicable, and the <code>object</code> connection closed.</p>
<p><code>mode</code> is only used if an object is created and indicates the type of object to be
created. An unsupported mode will cause the connection to be closed.
The mode type, if set, must always be consistent with the OPEN_FLAG_DIRECTORY and
OPEN_FLAG_NOT_DIRECTORY flags, even if an object is not being created. If an object is not
being created, <code>mode</code> is otherwise ignored. If an object is being created and the mode
type is not set, a directory will be created if OPEN_FLAG_DIRECTORY is set (explicitly or
implicitly), or otherwise a server chosen object type.</p>


#### Request {#Directory1.Open_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>mode</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>path</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr><tr>
            <td><code>object</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Node'>Node</a>&gt;</code>
            </td>
        </tr></table>



### QueryFilesystem {#Directory1.QueryFilesystem}

<p>Query the filesystem for filesystem-specific information.</p>


#### Request {#Directory1.QueryFilesystem_Request}
&lt;EMPTY&gt;


#### Response {#Directory1.QueryFilesystem_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#FilesystemInfo'>FilesystemInfo</a>?</code>
            </td>
        </tr></table>

### ReadDirents {#Directory1.ReadDirents}

<p>Reads a collection of variably sized dirents into a buffer.
The number of dirents in a directory may be very large: akin to
calling read multiple times on a file, directories have a seek
offset which is updated on subsequent calls to ReadDirents.
Each call to ReadDirents will only return whole dirent structures,
they will not get split across ReadDirent calls.</p>
<p>These dirents are of the form:</p>
<pre><code>struct dirent {
  // Describes the inode of the entry.
  uint64 ino;
  // Describes the length of the dirent name in bytes.
  uint8 size;
  // Describes the type of the entry. Aligned with the
  // POSIX d_type values. Use `DIRENT_TYPE_*` constants.
  uint8 type;
  // Unterminated name of entry.
  char name[0];
}
</code></pre>
<p>This method does not require any rights, since one could always probe for
directory contents by triggering name conflicts during file creation.</p>


#### Request {#Directory1.ReadDirents_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>max_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Directory1.ReadDirents_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>dirents</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr></table>

### Reopen {#Directory1.Reopen}

<p>Creates another connection to the same node.</p>
<ul>
<li><code>options</code> options applicable to both <code>Open</code> and <code>Reopen</code>,
including negotiating protocol and restricting rights.
See <a class='link' href='#ConnectionOptions'>ConnectionOptions</a>.</li>
<li><code>object_request</code> is the server end of a channel created for the new
connection. The caller may proceed to send messages on the
corresponding client end right away.</li>
</ul>
<p>For files, the cloned connection and the original connection have
independent seek offsets.</p>


#### Request {#Directory1.Reopen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr><tr>
            <td><code>object_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### Rewind {#Directory1.Rewind}

<p>Resets the directory seek offset.</p>
<p>This method does not require any rights, similar to ReadDirents.</p>


#### Request {#Directory1.Rewind_Request}
&lt;EMPTY&gt;


#### Response {#Directory1.Rewind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetAttr {#Directory1.SetAttr}

<p>Updates information about the node.
<code>flags</code> may be any of <code>NODE_ATTRIBUTE_FLAG_*</code>.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#Directory1.SetAttr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes'>NodeAttributes</a></code>
            </td>
        </tr></table>


#### Response {#Directory1.SetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Sync {#Directory1.Sync}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method does not require any rights.</p>


#### Request {#Directory1.Sync_Request}
&lt;EMPTY&gt;


#### Response {#Directory1.Sync_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Sync2 {#Directory1.Sync2}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method will return when the filesystem server has flushed the
relevant updates to the underlying media, but does not guarantee the
underlying media has persisted the information, nor that any information
is committed to hardware. Clients may use <code>Sync</code> to ensure ordering
between operations.</p>
<p>This method does not require any rights.</p>


#### Request {#Directory1.Sync2_Request}
&lt;EMPTY&gt;


#### Response {#Directory1.Sync2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Sync2_Result'>Node2_Sync2_Result</a></code>
            </td>
        </tr></table>

### UpdateAttributes {#Directory1.UpdateAttributes}

<p>Updates information about the node.</p>
<ul>
<li><code>attributes</code> the presence of a table field in <code>attributes</code> indicates
the intent to update the corresponding attribute.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.UPDATE_ATTRIBUTES'>Rights.UPDATE_ATTRIBUTES</a> right.</p>


#### Request {#Directory1.UpdateAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes2'>NodeAttributes2</a></code>
            </td>
        </tr></table>


#### Response {#Directory1.UpdateAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_UpdateAttributes_Result'>Node2_UpdateAttributes_Result</a></code>
            </td>
        </tr></table>

### Watch {#Directory1.Watch}

<p>Watches a directory, receiving events of added messages on the
watcher request channel.</p>
<p>The <code>watcher</code> handle will send messages of the form:</p>
<pre><code>struct {
  uint8 event;
  uint8 len;
  char name[];
};
</code></pre>
<p>Where names are NOT null-terminated.</p>
<p>This API is unstable; in the future, watcher will be a <code>DirectoryWatcher</code> client.</p>
<p>Mask specifies a bitmask of events to observe.
Options must be zero; it is reserved.</p>
<p>This method does not require any rights, similar to ReadDirents.</p>


#### Request {#Directory1.Watch_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mask</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>watcher</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#Directory1.Watch_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## Directory2 {#Directory2}
*Defined in [fuchsia.io/directory2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory2.fidl;l=9)*

<p>A <a class='link' href='#Node2'>Node2</a> that is capable of containing other nodes.</p>


### AddInotifyFilter {#Directory2.AddInotifyFilter}

<p>Adds a new inotify filter for an object relative to this directory object.</p>
<ul>
<li>
<p>'filter` is a mask of different inotify events that need to be watched by the server
for a specific file/directory.</p>
</li>
<li>
<p><code>path</code> may contain multiple segments, separated by &quot;/&quot; characters,
and should never be empty; i.e., &quot;&quot; is an invalid path. Paths should not contain
a leading &quot;/&quot;.</p>
</li>
</ul>
<p>+<code>watch_descriptor</code> is client assigned value to identify a filter.
Server shouldn't trust the client-assigned watch_descriptor. They should just send it
back to the client in the socket.
This value is not used by server, but it is returned back as part of InotifyEvent,
to help the client correlate filter with events on this filter.</p>
<ul>
<li><code>socket</code> is shared between different filter objects i.e every new filter will
have a different server end of the socket and there will be a single client end per
inotify instance on inotify init.</li>
</ul>


#### Request {#Directory2.AddInotifyFilter_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code><a class='link' href='#Path'>Path</a></code>
            </td>
        </tr><tr>
            <td><code>filter</code></td>
            <td>
                <code><a class='link' href='#InotifyWatchMask'>InotifyWatchMask</a></code>
            </td>
        </tr><tr>
            <td><code>watch_descriptor</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>


#### Response {#Directory2.AddInotifyFilter_Response}
&lt;EMPTY&gt;

### AdvisoryLock {#Directory2.AdvisoryLock}

<p>Acquires an advisory lock on the underlying file.</p>
<p>The lock lasts until either this connection is closed or
this method is called with |AdvisoryLockType.UNLOCK| to release the lock
explicitly.</p>
<p>Advisory locks are purely advisory. They do not prevent actual read or
write operations from occurring on the file, either through this
connection or through other connections.</p>
<p>This method requires the following rights:</p>
<ul>
<li><a class='link' href='#Rights.READ_BYTES'>Rights.READ_BYTES</a> if <code>request.type</code> is <a class='link' href='#AdvisoryLockType.READ'>AdvisoryLockType.READ</a>.</li>
<li><a class='link' href='#Rights.WRITE_BYTES'>Rights.WRITE_BYTES</a> if <code>request.type</code> is
<a class='link' href='#AdvisoryLockType.WRITE'>AdvisoryLockType.WRITE</a>.</li>
</ul>
<h1>Errors</h1>
<ul>
<li><code>ZX_ERR_BAD_STATE</code> The specified type of lock cannot be acquired. For
example, another connection might hold a conflicting lock type.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code> This file does not support advisory locking.</li>
<li><code>ZX_ERR_ACCESS_DENIED</code> This connection does not have sufficient rights
to acquire the given type of lock.</li>
</ul>


#### Request {#Directory2.AdvisoryLock_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#AdvisoryLockRequest'>AdvisoryLockRequest</a></code>
            </td>
        </tr></table>


#### Response {#Directory2.AdvisoryLock_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AdvisoryLocking_AdvisoryLock_Result'>AdvisoryLocking_AdvisoryLock_Result</a></code>
            </td>
        </tr></table>

### Close2 {#Directory2.Close2}

<p>Terminates the connection to the node.</p>
<p>After calling <code>Close</code>, the client must not send any other requests.
The result of <code>Close</code> arrives as an epitaph, where the channel is closed
by the server upon processing this operation.</p>
<p>Closing the client end of the channel should be semantically equivalent
to calling <code>Close</code> without monitoring the status epitaph.</p>
<p>This method does not require any rights.</p>


#### Request {#Directory2.Close2_Request}
&lt;EMPTY&gt;


#### Response {#Directory2.Close2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Close2_Result'>Node2_Close2_Result</a></code>
            </td>
        </tr></table>

### Describe2 {#Directory2.Describe2}

<p>Returns extra connection information and auxiliary handles.</p>
<ul>
<li><code>query</code> specifies the fields in <code>ConnectionInfo</code> that the caller is
interested in.</li>
</ul>
<ul>
<li><code>info</code> see <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.</li>
</ul>
<p>When all known bits in <code>query</code> are set, the return value matches
the one from <a class='link' href='#OnConnectionInfo'>OnConnectionInfo</a>, as if the caller requested that event
using <a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>.</p>
<p>If the <code>Describe</code> operation fails, the connection is closed with the
associated error.</p>
<p>This method does not require any rights.</p>


#### Request {#Directory2.Describe2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfoQuery'>ConnectionInfoQuery</a></code>
            </td>
        </tr></table>


#### Response {#Directory2.Describe2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### Enumerate {#Directory2.Enumerate}

<p>Initiates a directory listing operation over the input channel,
starting at seek offset 0.</p>
<p>This method requires the <a class='link' href='#Rights.ENUMERATE'>Rights.ENUMERATE</a> right. If this right is
absent, <code>iterator</code> will be closed with a <code>ZX_ERR_ACCESS_DENIED</code> epitaph.</p>


#### Request {#Directory2.Enumerate_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#DirectoryEnumerateOptions'>DirectoryEnumerateOptions</a></code>
            </td>
        </tr><tr>
            <td><code>iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#DirectoryIterator'>DirectoryIterator</a>&gt;</code>
            </td>
        </tr></table>



### GetAttributes {#Directory2.GetAttributes}

<p>Acquires information about the node.</p>
<p>The attributes of a node should be stable, independent of the
specific protocol used to access it.</p>
<ul>
<li><code>query</code> a bit-mask specifying which attributes to fetch. The server
should not return more than necessary.</li>
</ul>
<ul>
<li><code>attributes</code> the returned attributes.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.GET_ATTRIBUTES'>Rights.GET_ATTRIBUTES</a> right.</p>


#### Request {#Directory2.GetAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#NodeAttributesQuery'>NodeAttributesQuery</a></code>
            </td>
        </tr></table>


#### Response {#Directory2.GetAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetAttributes_Result'>Node2_GetAttributes_Result</a></code>
            </td>
        </tr></table>

### GetToken2 {#Directory2.GetToken2}

<p>Acquires a token which can be used to identify this connection at
a later point in time.</p>
<p>This method does not require any rights. Note that the token identifies
the connection, hence carries the rights information on this connection.</p>


#### Request {#Directory2.GetToken2_Request}
&lt;EMPTY&gt;


#### Response {#Directory2.GetToken2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetToken2_Result'>Node2_GetToken2_Result</a></code>
            </td>
        </tr></table>

### Link2 {#Directory2.Link2}

<p>Creates a link to a node named <code>src</code> by the name <code>dst</code>,
in a directory represented by <code>dst_parent_token</code>.</p>
<p>Directories cannot be linked, to prevent reference cycles.</p>
<p><code>src</code> and <code>dst</code> must be valid node names.
See <a class='link' href='#Name'>Name</a> for what constitutes a valid name.</p>
<p>This method requires the following rights on both the current
connection, and the connection identified by <code>dst_parent_token</code>:</p>
<ul>
<li>
<p><a class='link' href='#Rights.ENUMERATE'>Rights.ENUMERATE</a></p>
</li>
<li>
<p><a class='link' href='#Rights.MODIFY_DIRECTORY'>Rights.MODIFY_DIRECTORY</a></p>
</li>
<li>
<p>error <code>ZX_ERR_INVALID_ARGS</code> if <code>src</code> or <code>dst</code> is invalid.</p>
</li>
<li>
<p>error <code>ZX_ERR_INVALID_ARGS</code> if <code>src</code> is a directory.</p>
</li>
</ul>


#### Request {#Directory2.Link2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>src</code></td>
            <td>
                <code><a class='link' href='#Name'>Name</a></code>
            </td>
        </tr><tr>
            <td><code>dst_parent_token</code></td>
            <td>
                <code><a class='link' href='#Token'>Token</a></code>
            </td>
        </tr><tr>
            <td><code>dst</code></td>
            <td>
                <code><a class='link' href='#Name'>Name</a></code>
            </td>
        </tr></table>


#### Response {#Directory2.Link2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Directory2_Link2_Result'>Directory2_Link2_Result</a></code>
            </td>
        </tr></table>

### OnConnectionInfo {#Directory2.OnConnectionInfo}

<p>An event produced eagerly by the server if requested by
<a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>. This event will be the
first message from the server, and is sent exactly once.</p>
<ul>
<li><code>info</code> See <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.
All members should be present.</li>
</ul>
<p>Different from <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OnOpen'>OnOpen</a>, an error during open/reopen is
always manifested as an epitaph.</p>




#### Response {#Directory2.OnConnectionInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### Open2 {#Directory2.Open2}

<p>Opens or creates a new node relative to this directory node.</p>
<ul>
<li><code>path</code> identifies the node to open.
If <code>path</code> contains multiple segments, then the directory is traversed,
one segment at a time, relative to the directory represented by this
connection.
See <a class='link' href='#Path'>Path</a> for what constitutes a valid path.
To open another connection to the current directory, use
<a class='link' href='#Node2.Reopen'>Node2.Reopen</a> instead.</li>
<li><code>mode</code> controls whether to open existing/create new etc.</li>
<li><code>options</code> additional options applicable to both <code>Open</code> and <code>Reopen</code>,
including negotiating protocol and restricting rights.
See <a class='link' href='#ConnectionOptions'>ConnectionOptions</a>.</li>
<li><code>object_request</code> is the server end of a channel created for the new
connection. The caller may proceed to send messages on the
corresponding client end right away.</li>
</ul>
<p>This method requires the following rights on the current connection:</p>
<ul>
<li><a class='link' href='#Rights.ENUMERATE'>Rights.ENUMERATE</a></li>
<li><a class='link' href='#Rights.TRAVERSE'>Rights.TRAVERSE</a></li>
</ul>
<p>Errors are presented as an epitaph on the <code>object_request</code> channel.</p>
<ul>
<li>error <code>ZX_ERR_ACCESS_DENIED</code> if the requested rights exceeds
what is allowed.</li>
<li>error <code>ZX_ERR_BAD_PATH</code> if <code>path</code> is invalid.</li>
</ul>


#### Request {#Directory2.Open2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code><a class='link' href='#Path'>Path</a></code>
            </td>
        </tr><tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#OpenMode'>OpenMode</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr><tr>
            <td><code>object_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### Rename {#Directory2.Rename}

<p>Renames a node named <code>src</code> to the name <code>dst</code>, in a directory represented
by <code>dst_parent_token</code>.</p>
<p><code>src</code> and <code>dst</code> must be valid node names.
See <a class='link' href='#Name'>Name</a> for what constitutes a valid name.</p>
<p>This method requires the following rights on both the current
connection, and the connection identified by <code>dst_parent_token</code>:</p>
<ul>
<li>
<p><a class='link' href='#Rights.ENUMERATE'>Rights.ENUMERATE</a></p>
</li>
<li>
<p><a class='link' href='#Rights.MODIFY_DIRECTORY'>Rights.MODIFY_DIRECTORY</a></p>
</li>
<li>
<p>error <code>ZX_ERR_INVALID_ARGS</code> if <code>src</code> or <code>dst</code> is invalid.</p>
</li>
</ul>


#### Request {#Directory2.Rename_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>src</code></td>
            <td>
                <code><a class='link' href='#Name'>Name</a></code>
            </td>
        </tr><tr>
            <td><code>dst_parent_token</code></td>
            <td>
                <code><a class='link' href='#Token'>Token</a></code>
            </td>
        </tr><tr>
            <td><code>dst</code></td>
            <td>
                <code><a class='link' href='#Name'>Name</a></code>
            </td>
        </tr></table>


#### Response {#Directory2.Rename_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Directory2_Rename_Result'>Directory2_Rename_Result</a></code>
            </td>
        </tr></table>

### Reopen {#Directory2.Reopen}

<p>Creates another connection to the same node.</p>
<ul>
<li><code>options</code> options applicable to both <code>Open</code> and <code>Reopen</code>,
including negotiating protocol and restricting rights.
See <a class='link' href='#ConnectionOptions'>ConnectionOptions</a>.</li>
<li><code>object_request</code> is the server end of a channel created for the new
connection. The caller may proceed to send messages on the
corresponding client end right away.</li>
</ul>
<p>For files, the cloned connection and the original connection have
independent seek offsets.</p>


#### Request {#Directory2.Reopen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr><tr>
            <td><code>object_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### Sync2 {#Directory2.Sync2}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method will return when the filesystem server has flushed the
relevant updates to the underlying media, but does not guarantee the
underlying media has persisted the information, nor that any information
is committed to hardware. Clients may use <code>Sync</code> to ensure ordering
between operations.</p>
<p>This method does not require any rights.</p>


#### Request {#Directory2.Sync2_Request}
&lt;EMPTY&gt;


#### Response {#Directory2.Sync2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Sync2_Result'>Node2_Sync2_Result</a></code>
            </td>
        </tr></table>

### Unlink {#Directory2.Unlink}

<p>Removes a child node from the this directory's list of entries.</p>
<p>Note: this does not guarantee that the underlying object is destroyed.
Although the link will be removed from the containing directory,
objects with multiple references (such as files which are still open)
will not actually be destroyed until all references are closed.</p>
<ul>
<li>error <code>ZX_ERR_ACCESS_DENIED</code> if the connection does not have
<a class='link' href='#Rights.WRITE_BYTES'>Rights.WRITE_BYTES</a>.</li>
<li>error <code>ZX_ERR_NOT_SUPPORTED</code> if the underlying filesystem does not
support writing.</li>
<li>error <code>ZX_ERR_BAD_PATH</code> if <code>name</code> is invalid.</li>
<li>error <code>ZX_ERR_NOT_EMPTY</code> if <code>name</code> refers to a non-empty directory.</li>
<li>error <code>ZX_ERR_UNAVAILABLE</code> if <code>name</code> refers to a mount point,
containing a remote channel.</li>
<li>error <code>ZX_ERR_NOT_DIR</code> if the options requested a directory but something other than a
directory was found.</li>
</ul>
<p>Other errors may be returned for filesystem-specific reasons.</p>
<p>This method requires the following rights:</p>
<ul>
<li><a class='link' href='#Rights.ENUMERATE'>Rights.ENUMERATE</a></li>
<li><a class='link' href='#Rights.MODIFY_DIRECTORY'>Rights.MODIFY_DIRECTORY</a></li>
</ul>


#### Request {#Directory2.Unlink_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#Name'>Name</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#UnlinkOptions'>UnlinkOptions</a></code>
            </td>
        </tr></table>


#### Response {#Directory2.Unlink_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Directory2_Unlink_Result'>Directory2_Unlink_Result</a></code>
            </td>
        </tr></table>

### UpdateAttributes {#Directory2.UpdateAttributes}

<p>Updates information about the node.</p>
<ul>
<li><code>attributes</code> the presence of a table field in <code>attributes</code> indicates
the intent to update the corresponding attribute.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.UPDATE_ATTRIBUTES'>Rights.UPDATE_ATTRIBUTES</a> right.</p>


#### Request {#Directory2.UpdateAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes2'>NodeAttributes2</a></code>
            </td>
        </tr></table>


#### Response {#Directory2.UpdateAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_UpdateAttributes_Result'>Node2_UpdateAttributes_Result</a></code>
            </td>
        </tr></table>

### Watch2 {#Directory2.Watch2}

<p>Watches a directory, monitoring events for children being added or
removed on the server end of the <code>watcher</code> channel.</p>
<p>Mask specifies a bit mask of events to observe.</p>
<p>This method requires the <a class='link' href='#Rights.ENUMERATE'>Rights.ENUMERATE</a> right. If this right is
absent, <code>watcher</code> will be closed with a <code>ZX_ERR_ACCESS_DENIED</code> epitaph.</p>


#### Request {#Directory2.Watch2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mask</code></td>
            <td>
                <code><a class='link' href='#DirectoryWatchMask'>DirectoryWatchMask</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#DirectoryWatchOptions'>DirectoryWatchOptions</a></code>
            </td>
        </tr><tr>
            <td><code>watcher</code></td>
            <td>
                <code>request&lt;<a class='link' href='#DirectoryWatcher2'>DirectoryWatcher2</a>&gt;</code>
            </td>
        </tr></table>



## DirectoryIterator {#DirectoryIterator}
*Defined in [fuchsia.io/directory-iterator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory-iterator.fidl;l=8)*



### GetNext {#DirectoryIterator.GetNext}

<p>Reads a collection of variably sized directory entries into a buffer.</p>
<p>The number of entries in a directory may be very large: akin to
calling read multiple times on a file, directories have a seek
offset which is updated on subsequent calls to <code>Enumerate</code>.
The caller should always use a receiving buffer size as large as the
maximum channel limit.</p>
<p>When the end of iteration is reached, the returned <code>entries</code> vector
will be empty.</p>
<p>This method does not require any rights, as the rights are checked
in the <a class='link' href='#Directory.Enumerate'>Directory.Enumerate</a> call.</p>


#### Request {#DirectoryIterator.GetNext_Request}
&lt;EMPTY&gt;


#### Response {#DirectoryIterator.GetNext_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DirectoryIterator_GetNext_Result'>DirectoryIterator_GetNext_Result</a></code>
            </td>
        </tr></table>

## DirectoryWatcher {#DirectoryWatcher}
*Defined in [fuchsia.io/directory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=169)*

<p>DirectoryWatcher transmits messages from a filesystem server
about events happening in the filesystem. Clients can register
new watchers using the <code>Directory.Watch</code> method, where they can
filter which events they want to receive notifications for.</p>


### OnEvent {#DirectoryWatcher.OnEvent}



#### Request {#DirectoryWatcher.OnEvent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr></table>



## DirectoryWatcher2 {#DirectoryWatcher2}
*Defined in [fuchsia.io/directory-watcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory-watcher.fidl;l=10)*

<p>DirectoryWatcher transmits messages from a filesystem server about
events happening in the filesystem. Clients can register new watchers
using the <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory.Watch'>Directory.Watch</a> method, where they can
filter which events they want to receive notifications for.</p>


### GetNext {#DirectoryWatcher2.GetNext}

<p>A hanging get to obtain the next batch of events.</p>
<p>The caller should always use a receiving buffer size as large as the
maximum channel limit.</p>
<p>Clients should attempt to maintain one in-flight <code>GetNext</code> call as much
as possible. If <code>GetNext</code> is not constantly polled, the filesystem
server might hit an upper limit on the number of buffered events,
resulting in dropping. Should this happen, the connection will be closed
with a <code>ZX_ERR_IO_OVERRUN</code> epitaph.</p>
<p>When the watched directory is deleted, this connection will be closed
with a <code>ZX_ERR_UNAVAILABLE</code> epitaph.
When the filesystem server is dying, this connection will be closed
with a <code>ZX_ERR_PEER_CLOSED</code> epitaph.</p>


#### Request {#DirectoryWatcher2.GetNext_Request}
&lt;EMPTY&gt;


#### Response {#DirectoryWatcher2.GetNext_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DirectoryWatchedEvent'>DirectoryWatchedEvent</a>&gt;[8192]</code>
            </td>
        </tr></table>

## File {#File}
*Defined in [fuchsia.io/file.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file.fidl;l=33)*



### AdvisoryLock {#File.AdvisoryLock}

<p>Acquires an advisory lock on the underlying file.</p>
<p>The lock lasts until either this connection is closed or
this method is called with |AdvisoryLockType.UNLOCK| to release the lock
explicitly.</p>
<p>Advisory locks are purely advisory. They do not prevent actual read or
write operations from occurring on the file, either through this
connection or through other connections.</p>
<p>This method requires the following rights:</p>
<ul>
<li><a class='link' href='#Rights.READ_BYTES'>Rights.READ_BYTES</a> if <code>request.type</code> is <a class='link' href='#AdvisoryLockType.READ'>AdvisoryLockType.READ</a>.</li>
<li><a class='link' href='#Rights.WRITE_BYTES'>Rights.WRITE_BYTES</a> if <code>request.type</code> is
<a class='link' href='#AdvisoryLockType.WRITE'>AdvisoryLockType.WRITE</a>.</li>
</ul>
<h1>Errors</h1>
<ul>
<li><code>ZX_ERR_BAD_STATE</code> The specified type of lock cannot be acquired. For
example, another connection might hold a conflicting lock type.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code> This file does not support advisory locking.</li>
<li><code>ZX_ERR_ACCESS_DENIED</code> This connection does not have sufficient rights
to acquire the given type of lock.</li>
</ul>


#### Request {#File.AdvisoryLock_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#AdvisoryLockRequest'>AdvisoryLockRequest</a></code>
            </td>
        </tr></table>


#### Response {#File.AdvisoryLock_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AdvisoryLocking_AdvisoryLock_Result'>AdvisoryLocking_AdvisoryLock_Result</a></code>
            </td>
        </tr></table>

### Clone {#File.Clone}

<p>Create another connection to the same remote object.</p>
<p><code>flags</code> may be any of:</p>
<ul>
<li><code>OPEN_RIGHT_*</code></li>
<li><code>OPEN_FLAG_APPEND</code></li>
<li><code>OPEN_FLAG_NO_REMOTE</code></li>
<li><code>OPEN_FLAG_DESCRIBE</code></li>
<li><code>CLONE_FLAG_SAME_RIGHTS</code></li>
</ul>
<p>All other flags are ignored.</p>
<p>The <code>OPEN_RIGHT_*</code> bits in <code>flags</code> request corresponding rights over the resulting
cloned object.
The cloned object must have rights less than or equal to the original object, otherwise
returns <code>ZX_ERR_ACCESS_DENIED</code>.
Alternatively, pass <code>CLONE_FLAG_SAME_RIGHTS</code> to inherit the rights on the source connection.
It is invalid to pass any of the <code>OPEN_RIGHT_*</code> flags together with
<code>CLONE_FLAG_SAME_RIGHTS</code>.</p>


#### Request {#File.Clone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>object</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Node'>Node</a>&gt;</code>
            </td>
        </tr></table>



### Close {#File.Close}

<p>Terminates connection with object.</p>
<p>This method does not require any rights.</p>


#### Request {#File.Close_Request}
&lt;EMPTY&gt;


#### Response {#File.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Close2 {#File.Close2}

<p>Terminates the connection to the node.</p>
<p>After calling <code>Close</code>, the client must not send any other requests.
The result of <code>Close</code> arrives as an epitaph, where the channel is closed
by the server upon processing this operation.</p>
<p>Closing the client end of the channel should be semantically equivalent
to calling <code>Close</code> without monitoring the status epitaph.</p>
<p>This method does not require any rights.</p>


#### Request {#File.Close2_Request}
&lt;EMPTY&gt;


#### Response {#File.Close2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Close2_Result'>Node2_Close2_Result</a></code>
            </td>
        </tr></table>

### Describe {#File.Describe}

<p>Returns extra information about the type of the object.
If the <code>Describe</code> operation fails, the connection is closed.</p>
<p>This method does not require any rights.</p>


#### Request {#File.Describe_Request}
&lt;EMPTY&gt;


#### Response {#File.Describe_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#NodeInfo'>NodeInfo</a></code>
            </td>
        </tr></table>

### Describe2 {#File.Describe2}

<p>Returns extra connection information and auxiliary handles.</p>
<ul>
<li><code>query</code> specifies the fields in <code>ConnectionInfo</code> that the caller is
interested in.</li>
</ul>
<ul>
<li><code>info</code> see <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.</li>
</ul>
<p>When all known bits in <code>query</code> are set, the return value matches
the one from <a class='link' href='#OnConnectionInfo'>OnConnectionInfo</a>, as if the caller requested that event
using <a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>.</p>
<p>If the <code>Describe</code> operation fails, the connection is closed with the
associated error.</p>
<p>This method does not require any rights.</p>


#### Request {#File.Describe2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfoQuery'>ConnectionInfoQuery</a></code>
            </td>
        </tr></table>


#### Response {#File.Describe2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### GetAttr {#File.GetAttr}

<p>Acquires information about the node.</p>
<p>This method does not require any rights.</p>


#### Request {#File.GetAttr_Request}
&lt;EMPTY&gt;


#### Response {#File.GetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes'>NodeAttributes</a></code>
            </td>
        </tr></table>

### GetAttributes {#File.GetAttributes}

<p>Acquires information about the node.</p>
<p>The attributes of a node should be stable, independent of the
specific protocol used to access it.</p>
<ul>
<li><code>query</code> a bit-mask specifying which attributes to fetch. The server
should not return more than necessary.</li>
</ul>
<ul>
<li><code>attributes</code> the returned attributes.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.GET_ATTRIBUTES'>Rights.GET_ATTRIBUTES</a> right.</p>


#### Request {#File.GetAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#NodeAttributesQuery'>NodeAttributesQuery</a></code>
            </td>
        </tr></table>


#### Response {#File.GetAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetAttributes_Result'>Node2_GetAttributes_Result</a></code>
            </td>
        </tr></table>

### GetBackingMemory {#File.GetBackingMemory}

<p>Acquires a <a class='link' href='#zx.handle:VMO'>zx.handle:VMO</a> representing this file, if
there is one, with the requested access rights.</p>
<ul>
<li>request <code>flags</code> a <a class='link' href='#VmoFlags'>VmoFlags</a> indicating the desired mode of access.</li>
</ul>
<ul>
<li>response <code>vmo</code> the requested <a class='link' href='#zx.handle:VMO'>zx.handle:VMO</a>.</li>
</ul>
<ul>
<li>error a <a class='link' href='#zx.status'>zx.status</a> value indicating the failure.</li>
</ul>
<p>This method requires the following rights:</p>
<ul>
<li><a class='link' href='#Rights.READ_BYTES'>Rights.READ_BYTES</a> if <code>flags</code> includes <a class='link' href='#VmoFlags.READ'>VmoFlags.READ</a>.</li>
<li><a class='link' href='#Rights.WRITE_BYTES'>Rights.WRITE_BYTES</a> if <code>flags</code> includes <a class='link' href='#VmoFlags.WRITE'>VmoFlags.WRITE</a>.</li>
<li><a class='link' href='#Rights.EXECUTE'>Rights.EXECUTE</a> if <code>flags</code> includes <a class='link' href='#VmoFlags.EXECUTE'>VmoFlags.EXECUTE</a>.</li>
</ul>


#### Request {#File.GetBackingMemory_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#VmoFlags'>VmoFlags</a></code>
            </td>
        </tr></table>


#### Response {#File.GetBackingMemory_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#File2_GetBackingMemory_Result'>File2_GetBackingMemory_Result</a></code>
            </td>
        </tr></table>

### GetBuffer {#File.GetBuffer}

<p>Acquires a buffer representing this file, if there is one, with the
requested access rights.</p>
<p><code>flags</code> may be any of <code>VMO_FLAG_*</code>.</p>
<p>This method requires following rights:</p>
<ul>
<li><code>OPEN_RIGHT_WRITABLE</code> if <code>flags</code> includes <code>VMO_FLAG_WRITE</code>.</li>
<li><code>OPEN_RIGHT_READABLE</code> if <code>flags</code> includes <code>VMO_FLAG_READ</code> or <code>VMO_FLAG_EXEC</code>.</li>
<li><code>OPEN_RIGHT_EXECUTABLE</code> if <code>flags</code> includes <code>VMO_FLAG_EXEC</code>.</li>
</ul>


#### Request {#File.GetBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#File.GetBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a>?</code>
            </td>
        </tr></table>

### GetFlags {#File.GetFlags}

<p>Acquires the <code>Directory.Open</code> rights and flags used to access this file.</p>
<p>This method does not require any rights.</p>


#### Request {#File.GetFlags_Request}
&lt;EMPTY&gt;


#### Response {#File.GetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetToken2 {#File.GetToken2}

<p>Acquires a token which can be used to identify this connection at
a later point in time.</p>
<p>This method does not require any rights. Note that the token identifies
the connection, hence carries the rights information on this connection.</p>


#### Request {#File.GetToken2_Request}
&lt;EMPTY&gt;


#### Response {#File.GetToken2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetToken2_Result'>Node2_GetToken2_Result</a></code>
            </td>
        </tr></table>

### IoToIo2Placeholder {#File.IoToIo2Placeholder}

<p>This message should never be sent or received.</p>
<p>This declaration exists to let keep the Rust bindings compiling as we add and remove
transitional elements from the fuchsia.io protocols. Without this declaration, the
users of the Rust bindings fail to compile when there aren't any transitional protocol
elements.</p>
<p><b>DEPRECATED </b></p>

#### Request {#File.IoToIo2Placeholder_Request}
&lt;EMPTY&gt;



### NodeGetFlags {#File.NodeGetFlags}

<p>Acquires the <code>Directory.Open</code> rights and flags used to access this file.</p>
<p>This method does not require any rights.
This method has the same functionality as GetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#File.NodeGetFlags_Request}
&lt;EMPTY&gt;


#### Response {#File.NodeGetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### NodeSetFlags {#File.NodeSetFlags}

<p>Changes the <code>Directory.Open</code> flags used to access the file.
Supported flags which can be turned on / off:</p>
<ul>
<li><code>OPEN_FLAG_APPEND</code></li>
</ul>
<p>This method does not require any rights.
This method has the same functionality as SetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#File.NodeSetFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#File.NodeSetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### OnConnectionInfo {#File.OnConnectionInfo}

<p>An event produced eagerly by the server if requested by
<a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>. This event will be the
first message from the server, and is sent exactly once.</p>
<ul>
<li><code>info</code> See <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.
All members should be present.</li>
</ul>
<p>Different from <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OnOpen'>OnOpen</a>, an error during open/reopen is
always manifested as an epitaph.</p>




#### Response {#File.OnConnectionInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### OnOpen {#File.OnOpen}

<p>An event produced eagerly by a FIDL server if requested by <code>OPEN_FLAG_DESCRIBE</code>.</p>
<p>Indicates the success or failure of the open operation, and optionally describes the
object. If the status is <code>ZX_OK</code>, <code>info</code> contains descriptive information about the object
(the same as would be returned by <code>Describe</code>).</p>




#### Response {#File.OnOpen_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#NodeInfo'>NodeInfo</a>?</code>
            </td>
        </tr></table>

### QueryFilesystem {#File.QueryFilesystem}

<p>Query the filesystem for filesystem-specific information.</p>


#### Request {#File.QueryFilesystem_Request}
&lt;EMPTY&gt;


#### Response {#File.QueryFilesystem_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#FilesystemInfo'>FilesystemInfo</a>?</code>
            </td>
        </tr></table>

### Read {#File.Read}

<p>Reads up to <code>count</code> bytes at the seek offset.
The seek offset is moved forward by the number of bytes read.</p>
<p>This method requires the following rights: <code>OPEN_RIGHT_READABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>
<p>Returns <code>ZX_ERR_OUT_OF_RANGE</code> if <code>count</code> is greater than <code>MAX_BUF</code>.</p>


#### Request {#File.Read_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#File.Read_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr></table>

### Read2 {#File.Read2}

<p>Reads up to 'count' bytes at the seek offset.
The seek offset is moved forward by the number of bytes read.</p>
<h2>Invariants</h2>
<ul>
<li>The returned <code>data.length</code> will never be greater than <code>count</code>.</li>
<li>If <code>data.length</code> is less than <code>count</code>, it means that the seek offset
has reached the end of file as part of this operation.</li>
<li>If <code>data.length</code> is zero while <code>count</code> is not, it means that the
seek offset is already at or beyond the end of file, and no data could
be read.</li>
<li>If <code>count</code> is zero, the server should perform all the checks ensuring
read access without actually read anything, and return an empty
<code>data</code> vector.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.READ_BYTES'>Rights.READ_BYTES</a> right.</p>
<p>Returns <code>ZX_ERR_OUT_OF_RANGE</code> if <code>count</code> is greater than <code>MAX_TRANSFER_SIZE</code>.</p>


#### Request {#File.Read2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#File.Read2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#File2_Read2_Result'>File2_Read2_Result</a></code>
            </td>
        </tr></table>

### ReadAt {#File.ReadAt}

<p>Reads up to <code>count</code> bytes at the provided offset.
Does not affect the seek offset.</p>
<p>This method requires the following rights: <code>OPEN_RIGHT_READABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>
<p>Returns <code>ZX_ERR_OUT_OF_RANGE</code> if <code>count</code> is greater than <code>MAX_BUF</code>.</p>


#### Request {#File.ReadAt_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#File.ReadAt_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr></table>

### ReadAt2 {#File.ReadAt2}

<p>Reads up to 'count' bytes at the provided offset.
Does not affect the seek offset.</p>
<h2>Invariants</h2>
<ul>
<li>The returned <code>data.length</code> will never be greater than <code>count</code>.</li>
<li>If <code>data.length</code> is less than <code>count</code>, it means that <code>ReadAt</code> has hit
the end of file as part of this operation.</li>
<li>If <code>data.length</code> is zero while <code>count</code> is not, it means that <code>offset</code>
is at or past the end of file, and no data can be read.</li>
<li>If <code>count</code> is zero, the server should perform all the checks ensuring
read access without actually reading anything, and return an empty
<code>data</code> vector.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.READ_BYTES'>Rights.READ_BYTES</a> right.</p>
<p>Returns <code>ZX_ERR_OUT_OF_RANGE</code> if <code>count</code> is greater than <code>MAX_TRANSFER_SIZE</code>.</p>


#### Request {#File.ReadAt2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#File.ReadAt2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#File2_ReadAt2_Result'>File2_ReadAt2_Result</a></code>
            </td>
        </tr></table>

### Reopen {#File.Reopen}

<p>Creates another connection to the same node.</p>
<ul>
<li><code>options</code> options applicable to both <code>Open</code> and <code>Reopen</code>,
including negotiating protocol and restricting rights.
See <a class='link' href='#ConnectionOptions'>ConnectionOptions</a>.</li>
<li><code>object_request</code> is the server end of a channel created for the new
connection. The caller may proceed to send messages on the
corresponding client end right away.</li>
</ul>
<p>For files, the cloned connection and the original connection have
independent seek offsets.</p>


#### Request {#File.Reopen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr><tr>
            <td><code>object_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### Resize {#File.Resize}

<p>Shrinks or grows the file size to 'length' bytes.</p>
<p>If file size is reduced by this operation, the extra trailing data'
is discarded.
If file size is increased by this operation, the extended area appears
as if it was zeroed.</p>
<p>This method requires the <a class='link' href='#Rights.WRITE_BYTES'>Rights.WRITE_BYTES</a> right.</p>


#### Request {#File.Resize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#File.Resize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#File2_Resize_Result'>File2_Resize_Result</a></code>
            </td>
        </tr></table>

### Seek {#File.Seek}

<p>Moves the offset at which the next invocation of <code>Read()</code> or <code>Write()</code> will
occur.</p>
<p>This method does not require any rights.</p>


#### Request {#File.Seek_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>offset</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr><tr>
            <td><code>start</code></td>
            <td>
                <code><a class='link' href='#SeekOrigin'>SeekOrigin</a></code>
            </td>
        </tr></table>


#### Response {#File.Seek_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### Seek2 {#File.Seek2}

<p>Moves the offset at which the next invocation of <a class='link' href='#Read'>Read</a> or <a class='link' href='#Write'>Write</a>
will occur. The seek offset is specific to each file connection.</p>
<ul>
<li>request <code>origin</code> the reference point where <code>offset</code> will be based on.</li>
<li>request <code>offset</code> the number of bytes to seek.</li>
</ul>
<ul>
<li>response <code>offset_from_start</code> the adjusted seek offset, from the start
of the file.</li>
</ul>
<p>This method does not require any rights.</p>


#### Request {#File.Seek2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>origin</code></td>
            <td>
                <code><a class='link' href='#SeekOrigin'>SeekOrigin</a></code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response {#File.Seek2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#File2_Seek2_Result'>File2_Seek2_Result</a></code>
            </td>
        </tr></table>

### SetAttr {#File.SetAttr}

<p>Updates information about the node.
<code>flags</code> may be any of <code>NODE_ATTRIBUTE_FLAG_*</code>.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#File.SetAttr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes'>NodeAttributes</a></code>
            </td>
        </tr></table>


#### Response {#File.SetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetFlags {#File.SetFlags}

<p>Changes the <code>Directory.Open</code> flags used to access the file.
Supported flags which can be turned on / off:</p>
<ul>
<li><code>OPEN_FLAG_APPEND</code></li>
</ul>
<p>This method does not require any rights.</p>


#### Request {#File.SetFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#File.SetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Sync {#File.Sync}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method does not require any rights.</p>


#### Request {#File.Sync_Request}
&lt;EMPTY&gt;


#### Response {#File.Sync_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Sync2 {#File.Sync2}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method will return when the filesystem server has flushed the
relevant updates to the underlying media, but does not guarantee the
underlying media has persisted the information, nor that any information
is committed to hardware. Clients may use <code>Sync</code> to ensure ordering
between operations.</p>
<p>This method does not require any rights.</p>


#### Request {#File.Sync2_Request}
&lt;EMPTY&gt;


#### Response {#File.Sync2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Sync2_Result'>Node2_Sync2_Result</a></code>
            </td>
        </tr></table>

### Truncate {#File.Truncate}

<p>Shrinks the file size to 'length' bytes.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#File.Truncate_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#File.Truncate_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### UpdateAttributes {#File.UpdateAttributes}

<p>Updates information about the node.</p>
<ul>
<li><code>attributes</code> the presence of a table field in <code>attributes</code> indicates
the intent to update the corresponding attribute.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.UPDATE_ATTRIBUTES'>Rights.UPDATE_ATTRIBUTES</a> right.</p>


#### Request {#File.UpdateAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes2'>NodeAttributes2</a></code>
            </td>
        </tr></table>


#### Response {#File.UpdateAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_UpdateAttributes_Result'>Node2_UpdateAttributes_Result</a></code>
            </td>
        </tr></table>

### Write {#File.Write}

<p>Writes data at the seek offset.
The seek offset is moved forward by the number of bytes written.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#File.Write_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr></table>


#### Response {#File.Write_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>actual</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### Write2 {#File.Write2}

<p>Writes data at the seek offset.
The seek offset is moved forward by the number of bytes written.
If the file is in append mode, the seek offset is first set to the end
of the file, followed by the write, in one atomic step.</p>
<p>The file size may grow if the seek offset plus <code>data.length</code> is beyond
the current end of file.</p>
<ul>
<li>request <code>data</code> the byte buffer to write to the file.</li>
</ul>
<ul>
<li>response <code>actual_count</code> the number of bytes written.</li>
</ul>
<h2>Invariants</h2>
<ul>
<li>The returned <code>actual_count</code> will never be greater than <code>data.length</code>.</li>
<li>If the server is unable to write all the data due to e.g. not enough
space, <code>actual_count</code> may be less than <code>data.length</code>.</li>
<li>If <code>data.length</code> is zero, the server should perform all the checks
ensuring write access without mutating the file. The seek offset
is still updated if in append mode.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.WRITE_BYTES'>Rights.WRITE_BYTES</a> right.</p>


#### Request {#File.Write2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#Transfer'>Transfer</a></code>
            </td>
        </tr></table>


#### Response {#File.Write2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#File2_Write2_Result'>File2_Write2_Result</a></code>
            </td>
        </tr></table>

### WriteAt {#File.WriteAt}

<p>Writes data to the provided offset.
Does not affect the seek offset.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#File.WriteAt_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#File.WriteAt_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>actual</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### WriteAt2 {#File.WriteAt2}

<p>Writes data at the provided offset.
Does not affect the seek offset.</p>
<p>The file size may grow if <code>offset</code> plus <code>data.length</code> is past the
current end of file.</p>
<ul>
<li>request <code>data</code> the byte buffer to write to the file.</li>
<li>request <code>offset</code> the offset from start of the file to begin writing.</li>
</ul>
<ul>
<li>response <code>actual_count</code> the number of bytes written.</li>
</ul>
<h2>Invariants</h2>
<ul>
<li>The returned <code>actual_count</code> will never be greater than <code>data.length</code>.</li>
<li>If the server is unable to write all the data due to e.g. not enough
space, <code>actual_count</code> may be less than <code>data.length</code>.</li>
<li>If <code>data.length</code> is zero, the server should perform all the checks
ensuring write access without mutating the file.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.WRITE_BYTES'>Rights.WRITE_BYTES</a> right.</p>


#### Request {#File.WriteAt2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#Transfer'>Transfer</a></code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#File.WriteAt2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#File2_WriteAt2_Result'>File2_WriteAt2_Result</a></code>
            </td>
        </tr></table>

## File1 {#File1}
*Defined in [fuchsia.io/file.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file.fidl;l=39)*

<p>File defines the interface of a node which contains a flat layout of data.</p>


### Clone {#File1.Clone}

<p>Create another connection to the same remote object.</p>
<p><code>flags</code> may be any of:</p>
<ul>
<li><code>OPEN_RIGHT_*</code></li>
<li><code>OPEN_FLAG_APPEND</code></li>
<li><code>OPEN_FLAG_NO_REMOTE</code></li>
<li><code>OPEN_FLAG_DESCRIBE</code></li>
<li><code>CLONE_FLAG_SAME_RIGHTS</code></li>
</ul>
<p>All other flags are ignored.</p>
<p>The <code>OPEN_RIGHT_*</code> bits in <code>flags</code> request corresponding rights over the resulting
cloned object.
The cloned object must have rights less than or equal to the original object, otherwise
returns <code>ZX_ERR_ACCESS_DENIED</code>.
Alternatively, pass <code>CLONE_FLAG_SAME_RIGHTS</code> to inherit the rights on the source connection.
It is invalid to pass any of the <code>OPEN_RIGHT_*</code> flags together with
<code>CLONE_FLAG_SAME_RIGHTS</code>.</p>


#### Request {#File1.Clone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>object</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Node'>Node</a>&gt;</code>
            </td>
        </tr></table>



### Close {#File1.Close}

<p>Terminates connection with object.</p>
<p>This method does not require any rights.</p>


#### Request {#File1.Close_Request}
&lt;EMPTY&gt;


#### Response {#File1.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Close2 {#File1.Close2}

<p>Terminates the connection to the node.</p>
<p>After calling <code>Close</code>, the client must not send any other requests.
The result of <code>Close</code> arrives as an epitaph, where the channel is closed
by the server upon processing this operation.</p>
<p>Closing the client end of the channel should be semantically equivalent
to calling <code>Close</code> without monitoring the status epitaph.</p>
<p>This method does not require any rights.</p>


#### Request {#File1.Close2_Request}
&lt;EMPTY&gt;


#### Response {#File1.Close2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Close2_Result'>Node2_Close2_Result</a></code>
            </td>
        </tr></table>

### Describe {#File1.Describe}

<p>Returns extra information about the type of the object.
If the <code>Describe</code> operation fails, the connection is closed.</p>
<p>This method does not require any rights.</p>


#### Request {#File1.Describe_Request}
&lt;EMPTY&gt;


#### Response {#File1.Describe_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#NodeInfo'>NodeInfo</a></code>
            </td>
        </tr></table>

### Describe2 {#File1.Describe2}

<p>Returns extra connection information and auxiliary handles.</p>
<ul>
<li><code>query</code> specifies the fields in <code>ConnectionInfo</code> that the caller is
interested in.</li>
</ul>
<ul>
<li><code>info</code> see <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.</li>
</ul>
<p>When all known bits in <code>query</code> are set, the return value matches
the one from <a class='link' href='#OnConnectionInfo'>OnConnectionInfo</a>, as if the caller requested that event
using <a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>.</p>
<p>If the <code>Describe</code> operation fails, the connection is closed with the
associated error.</p>
<p>This method does not require any rights.</p>


#### Request {#File1.Describe2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfoQuery'>ConnectionInfoQuery</a></code>
            </td>
        </tr></table>


#### Response {#File1.Describe2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### GetAttr {#File1.GetAttr}

<p>Acquires information about the node.</p>
<p>This method does not require any rights.</p>


#### Request {#File1.GetAttr_Request}
&lt;EMPTY&gt;


#### Response {#File1.GetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes'>NodeAttributes</a></code>
            </td>
        </tr></table>

### GetAttributes {#File1.GetAttributes}

<p>Acquires information about the node.</p>
<p>The attributes of a node should be stable, independent of the
specific protocol used to access it.</p>
<ul>
<li><code>query</code> a bit-mask specifying which attributes to fetch. The server
should not return more than necessary.</li>
</ul>
<ul>
<li><code>attributes</code> the returned attributes.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.GET_ATTRIBUTES'>Rights.GET_ATTRIBUTES</a> right.</p>


#### Request {#File1.GetAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#NodeAttributesQuery'>NodeAttributesQuery</a></code>
            </td>
        </tr></table>


#### Response {#File1.GetAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetAttributes_Result'>Node2_GetAttributes_Result</a></code>
            </td>
        </tr></table>

### GetBuffer {#File1.GetBuffer}

<p>Acquires a buffer representing this file, if there is one, with the
requested access rights.</p>
<p><code>flags</code> may be any of <code>VMO_FLAG_*</code>.</p>
<p>This method requires following rights:</p>
<ul>
<li><code>OPEN_RIGHT_WRITABLE</code> if <code>flags</code> includes <code>VMO_FLAG_WRITE</code>.</li>
<li><code>OPEN_RIGHT_READABLE</code> if <code>flags</code> includes <code>VMO_FLAG_READ</code> or <code>VMO_FLAG_EXEC</code>.</li>
<li><code>OPEN_RIGHT_EXECUTABLE</code> if <code>flags</code> includes <code>VMO_FLAG_EXEC</code>.</li>
</ul>


#### Request {#File1.GetBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#File1.GetBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a>?</code>
            </td>
        </tr></table>

### GetFlags {#File1.GetFlags}

<p>Acquires the <code>Directory.Open</code> rights and flags used to access this file.</p>
<p>This method does not require any rights.</p>


#### Request {#File1.GetFlags_Request}
&lt;EMPTY&gt;


#### Response {#File1.GetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetToken2 {#File1.GetToken2}

<p>Acquires a token which can be used to identify this connection at
a later point in time.</p>
<p>This method does not require any rights. Note that the token identifies
the connection, hence carries the rights information on this connection.</p>


#### Request {#File1.GetToken2_Request}
&lt;EMPTY&gt;


#### Response {#File1.GetToken2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetToken2_Result'>Node2_GetToken2_Result</a></code>
            </td>
        </tr></table>

### IoToIo2Placeholder {#File1.IoToIo2Placeholder}

<p>This message should never be sent or received.</p>
<p>This declaration exists to let keep the Rust bindings compiling as we add and remove
transitional elements from the fuchsia.io protocols. Without this declaration, the
users of the Rust bindings fail to compile when there aren't any transitional protocol
elements.</p>
<p><b>DEPRECATED </b></p>

#### Request {#File1.IoToIo2Placeholder_Request}
&lt;EMPTY&gt;



### NodeGetFlags {#File1.NodeGetFlags}

<p>Acquires the <code>Directory.Open</code> rights and flags used to access this file.</p>
<p>This method does not require any rights.
This method has the same functionality as GetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#File1.NodeGetFlags_Request}
&lt;EMPTY&gt;


#### Response {#File1.NodeGetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### NodeSetFlags {#File1.NodeSetFlags}

<p>Changes the <code>Directory.Open</code> flags used to access the file.
Supported flags which can be turned on / off:</p>
<ul>
<li><code>OPEN_FLAG_APPEND</code></li>
</ul>
<p>This method does not require any rights.
This method has the same functionality as SetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#File1.NodeSetFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#File1.NodeSetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### OnConnectionInfo {#File1.OnConnectionInfo}

<p>An event produced eagerly by the server if requested by
<a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>. This event will be the
first message from the server, and is sent exactly once.</p>
<ul>
<li><code>info</code> See <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.
All members should be present.</li>
</ul>
<p>Different from <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OnOpen'>OnOpen</a>, an error during open/reopen is
always manifested as an epitaph.</p>




#### Response {#File1.OnConnectionInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### OnOpen {#File1.OnOpen}

<p>An event produced eagerly by a FIDL server if requested by <code>OPEN_FLAG_DESCRIBE</code>.</p>
<p>Indicates the success or failure of the open operation, and optionally describes the
object. If the status is <code>ZX_OK</code>, <code>info</code> contains descriptive information about the object
(the same as would be returned by <code>Describe</code>).</p>




#### Response {#File1.OnOpen_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#NodeInfo'>NodeInfo</a>?</code>
            </td>
        </tr></table>

### QueryFilesystem {#File1.QueryFilesystem}

<p>Query the filesystem for filesystem-specific information.</p>


#### Request {#File1.QueryFilesystem_Request}
&lt;EMPTY&gt;


#### Response {#File1.QueryFilesystem_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#FilesystemInfo'>FilesystemInfo</a>?</code>
            </td>
        </tr></table>

### Read {#File1.Read}

<p>Reads up to <code>count</code> bytes at the seek offset.
The seek offset is moved forward by the number of bytes read.</p>
<p>This method requires the following rights: <code>OPEN_RIGHT_READABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>
<p>Returns <code>ZX_ERR_OUT_OF_RANGE</code> if <code>count</code> is greater than <code>MAX_BUF</code>.</p>


#### Request {#File1.Read_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#File1.Read_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr></table>

### ReadAt {#File1.ReadAt}

<p>Reads up to <code>count</code> bytes at the provided offset.
Does not affect the seek offset.</p>
<p>This method requires the following rights: <code>OPEN_RIGHT_READABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>
<p>Returns <code>ZX_ERR_OUT_OF_RANGE</code> if <code>count</code> is greater than <code>MAX_BUF</code>.</p>


#### Request {#File1.ReadAt_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#File1.ReadAt_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr></table>

### Reopen {#File1.Reopen}

<p>Creates another connection to the same node.</p>
<ul>
<li><code>options</code> options applicable to both <code>Open</code> and <code>Reopen</code>,
including negotiating protocol and restricting rights.
See <a class='link' href='#ConnectionOptions'>ConnectionOptions</a>.</li>
<li><code>object_request</code> is the server end of a channel created for the new
connection. The caller may proceed to send messages on the
corresponding client end right away.</li>
</ul>
<p>For files, the cloned connection and the original connection have
independent seek offsets.</p>


#### Request {#File1.Reopen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr><tr>
            <td><code>object_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### Seek {#File1.Seek}

<p>Moves the offset at which the next invocation of <code>Read()</code> or <code>Write()</code> will
occur.</p>
<p>This method does not require any rights.</p>


#### Request {#File1.Seek_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>offset</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr><tr>
            <td><code>start</code></td>
            <td>
                <code><a class='link' href='#SeekOrigin'>SeekOrigin</a></code>
            </td>
        </tr></table>


#### Response {#File1.Seek_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### SetAttr {#File1.SetAttr}

<p>Updates information about the node.
<code>flags</code> may be any of <code>NODE_ATTRIBUTE_FLAG_*</code>.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#File1.SetAttr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes'>NodeAttributes</a></code>
            </td>
        </tr></table>


#### Response {#File1.SetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetFlags {#File1.SetFlags}

<p>Changes the <code>Directory.Open</code> flags used to access the file.
Supported flags which can be turned on / off:</p>
<ul>
<li><code>OPEN_FLAG_APPEND</code></li>
</ul>
<p>This method does not require any rights.</p>


#### Request {#File1.SetFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#File1.SetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Sync {#File1.Sync}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method does not require any rights.</p>


#### Request {#File1.Sync_Request}
&lt;EMPTY&gt;


#### Response {#File1.Sync_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Sync2 {#File1.Sync2}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method will return when the filesystem server has flushed the
relevant updates to the underlying media, but does not guarantee the
underlying media has persisted the information, nor that any information
is committed to hardware. Clients may use <code>Sync</code> to ensure ordering
between operations.</p>
<p>This method does not require any rights.</p>


#### Request {#File1.Sync2_Request}
&lt;EMPTY&gt;


#### Response {#File1.Sync2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Sync2_Result'>Node2_Sync2_Result</a></code>
            </td>
        </tr></table>

### Truncate {#File1.Truncate}

<p>Shrinks the file size to 'length' bytes.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#File1.Truncate_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#File1.Truncate_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### UpdateAttributes {#File1.UpdateAttributes}

<p>Updates information about the node.</p>
<ul>
<li><code>attributes</code> the presence of a table field in <code>attributes</code> indicates
the intent to update the corresponding attribute.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.UPDATE_ATTRIBUTES'>Rights.UPDATE_ATTRIBUTES</a> right.</p>


#### Request {#File1.UpdateAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes2'>NodeAttributes2</a></code>
            </td>
        </tr></table>


#### Response {#File1.UpdateAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_UpdateAttributes_Result'>Node2_UpdateAttributes_Result</a></code>
            </td>
        </tr></table>

### Write {#File1.Write}

<p>Writes data at the seek offset.
The seek offset is moved forward by the number of bytes written.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#File1.Write_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr></table>


#### Response {#File1.Write_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>actual</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### WriteAt {#File1.WriteAt}

<p>Writes data to the provided offset.
Does not affect the seek offset.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#File1.WriteAt_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#File1.WriteAt_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>actual</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

## File2 {#File2}
*Defined in [fuchsia.io/file2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=19)*

<p>A <a class='link' href='#Node2'>Node2</a> which contains a sequence of bytes of definite
length.</p>


### AdvisoryLock {#File2.AdvisoryLock}

<p>Acquires an advisory lock on the underlying file.</p>
<p>The lock lasts until either this connection is closed or
this method is called with |AdvisoryLockType.UNLOCK| to release the lock
explicitly.</p>
<p>Advisory locks are purely advisory. They do not prevent actual read or
write operations from occurring on the file, either through this
connection or through other connections.</p>
<p>This method requires the following rights:</p>
<ul>
<li><a class='link' href='#Rights.READ_BYTES'>Rights.READ_BYTES</a> if <code>request.type</code> is <a class='link' href='#AdvisoryLockType.READ'>AdvisoryLockType.READ</a>.</li>
<li><a class='link' href='#Rights.WRITE_BYTES'>Rights.WRITE_BYTES</a> if <code>request.type</code> is
<a class='link' href='#AdvisoryLockType.WRITE'>AdvisoryLockType.WRITE</a>.</li>
</ul>
<h1>Errors</h1>
<ul>
<li><code>ZX_ERR_BAD_STATE</code> The specified type of lock cannot be acquired. For
example, another connection might hold a conflicting lock type.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code> This file does not support advisory locking.</li>
<li><code>ZX_ERR_ACCESS_DENIED</code> This connection does not have sufficient rights
to acquire the given type of lock.</li>
</ul>


#### Request {#File2.AdvisoryLock_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#AdvisoryLockRequest'>AdvisoryLockRequest</a></code>
            </td>
        </tr></table>


#### Response {#File2.AdvisoryLock_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AdvisoryLocking_AdvisoryLock_Result'>AdvisoryLocking_AdvisoryLock_Result</a></code>
            </td>
        </tr></table>

### Close2 {#File2.Close2}

<p>Terminates the connection to the node.</p>
<p>After calling <code>Close</code>, the client must not send any other requests.
The result of <code>Close</code> arrives as an epitaph, where the channel is closed
by the server upon processing this operation.</p>
<p>Closing the client end of the channel should be semantically equivalent
to calling <code>Close</code> without monitoring the status epitaph.</p>
<p>This method does not require any rights.</p>


#### Request {#File2.Close2_Request}
&lt;EMPTY&gt;


#### Response {#File2.Close2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Close2_Result'>Node2_Close2_Result</a></code>
            </td>
        </tr></table>

### Describe2 {#File2.Describe2}

<p>Returns extra connection information and auxiliary handles.</p>
<ul>
<li><code>query</code> specifies the fields in <code>ConnectionInfo</code> that the caller is
interested in.</li>
</ul>
<ul>
<li><code>info</code> see <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.</li>
</ul>
<p>When all known bits in <code>query</code> are set, the return value matches
the one from <a class='link' href='#OnConnectionInfo'>OnConnectionInfo</a>, as if the caller requested that event
using <a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>.</p>
<p>If the <code>Describe</code> operation fails, the connection is closed with the
associated error.</p>
<p>This method does not require any rights.</p>


#### Request {#File2.Describe2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfoQuery'>ConnectionInfoQuery</a></code>
            </td>
        </tr></table>


#### Response {#File2.Describe2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### GetAttributes {#File2.GetAttributes}

<p>Acquires information about the node.</p>
<p>The attributes of a node should be stable, independent of the
specific protocol used to access it.</p>
<ul>
<li><code>query</code> a bit-mask specifying which attributes to fetch. The server
should not return more than necessary.</li>
</ul>
<ul>
<li><code>attributes</code> the returned attributes.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.GET_ATTRIBUTES'>Rights.GET_ATTRIBUTES</a> right.</p>


#### Request {#File2.GetAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#NodeAttributesQuery'>NodeAttributesQuery</a></code>
            </td>
        </tr></table>


#### Response {#File2.GetAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetAttributes_Result'>Node2_GetAttributes_Result</a></code>
            </td>
        </tr></table>

### GetBackingMemory {#File2.GetBackingMemory}

<p>Acquires a <a class='link' href='#zx.handle:VMO'>zx.handle:VMO</a> representing this file, if
there is one, with the requested access rights.</p>
<ul>
<li>request <code>flags</code> a <a class='link' href='#VmoFlags'>VmoFlags</a> indicating the desired mode of access.</li>
</ul>
<ul>
<li>response <code>vmo</code> the requested <a class='link' href='#zx.handle:VMO'>zx.handle:VMO</a>.</li>
</ul>
<ul>
<li>error a <a class='link' href='#zx.status'>zx.status</a> value indicating the failure.</li>
</ul>
<p>This method requires the following rights:</p>
<ul>
<li><a class='link' href='#Rights.READ_BYTES'>Rights.READ_BYTES</a> if <code>flags</code> includes <a class='link' href='#VmoFlags.READ'>VmoFlags.READ</a>.</li>
<li><a class='link' href='#Rights.WRITE_BYTES'>Rights.WRITE_BYTES</a> if <code>flags</code> includes <a class='link' href='#VmoFlags.WRITE'>VmoFlags.WRITE</a>.</li>
<li><a class='link' href='#Rights.EXECUTE'>Rights.EXECUTE</a> if <code>flags</code> includes <a class='link' href='#VmoFlags.EXECUTE'>VmoFlags.EXECUTE</a>.</li>
</ul>


#### Request {#File2.GetBackingMemory_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#VmoFlags'>VmoFlags</a></code>
            </td>
        </tr></table>


#### Response {#File2.GetBackingMemory_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#File2_GetBackingMemory_Result'>File2_GetBackingMemory_Result</a></code>
            </td>
        </tr></table>

### GetToken2 {#File2.GetToken2}

<p>Acquires a token which can be used to identify this connection at
a later point in time.</p>
<p>This method does not require any rights. Note that the token identifies
the connection, hence carries the rights information on this connection.</p>


#### Request {#File2.GetToken2_Request}
&lt;EMPTY&gt;


#### Response {#File2.GetToken2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetToken2_Result'>Node2_GetToken2_Result</a></code>
            </td>
        </tr></table>

### OnConnectionInfo {#File2.OnConnectionInfo}

<p>An event produced eagerly by the server if requested by
<a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>. This event will be the
first message from the server, and is sent exactly once.</p>
<ul>
<li><code>info</code> See <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.
All members should be present.</li>
</ul>
<p>Different from <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OnOpen'>OnOpen</a>, an error during open/reopen is
always manifested as an epitaph.</p>




#### Response {#File2.OnConnectionInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### Read2 {#File2.Read2}

<p>Reads up to 'count' bytes at the seek offset.
The seek offset is moved forward by the number of bytes read.</p>
<h2>Invariants</h2>
<ul>
<li>The returned <code>data.length</code> will never be greater than <code>count</code>.</li>
<li>If <code>data.length</code> is less than <code>count</code>, it means that the seek offset
has reached the end of file as part of this operation.</li>
<li>If <code>data.length</code> is zero while <code>count</code> is not, it means that the
seek offset is already at or beyond the end of file, and no data could
be read.</li>
<li>If <code>count</code> is zero, the server should perform all the checks ensuring
read access without actually read anything, and return an empty
<code>data</code> vector.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.READ_BYTES'>Rights.READ_BYTES</a> right.</p>
<p>Returns <code>ZX_ERR_OUT_OF_RANGE</code> if <code>count</code> is greater than <code>MAX_TRANSFER_SIZE</code>.</p>


#### Request {#File2.Read2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#File2.Read2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#File2_Read2_Result'>File2_Read2_Result</a></code>
            </td>
        </tr></table>

### ReadAt2 {#File2.ReadAt2}

<p>Reads up to 'count' bytes at the provided offset.
Does not affect the seek offset.</p>
<h2>Invariants</h2>
<ul>
<li>The returned <code>data.length</code> will never be greater than <code>count</code>.</li>
<li>If <code>data.length</code> is less than <code>count</code>, it means that <code>ReadAt</code> has hit
the end of file as part of this operation.</li>
<li>If <code>data.length</code> is zero while <code>count</code> is not, it means that <code>offset</code>
is at or past the end of file, and no data can be read.</li>
<li>If <code>count</code> is zero, the server should perform all the checks ensuring
read access without actually reading anything, and return an empty
<code>data</code> vector.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.READ_BYTES'>Rights.READ_BYTES</a> right.</p>
<p>Returns <code>ZX_ERR_OUT_OF_RANGE</code> if <code>count</code> is greater than <code>MAX_TRANSFER_SIZE</code>.</p>


#### Request {#File2.ReadAt2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#File2.ReadAt2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#File2_ReadAt2_Result'>File2_ReadAt2_Result</a></code>
            </td>
        </tr></table>

### Reopen {#File2.Reopen}

<p>Creates another connection to the same node.</p>
<ul>
<li><code>options</code> options applicable to both <code>Open</code> and <code>Reopen</code>,
including negotiating protocol and restricting rights.
See <a class='link' href='#ConnectionOptions'>ConnectionOptions</a>.</li>
<li><code>object_request</code> is the server end of a channel created for the new
connection. The caller may proceed to send messages on the
corresponding client end right away.</li>
</ul>
<p>For files, the cloned connection and the original connection have
independent seek offsets.</p>


#### Request {#File2.Reopen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr><tr>
            <td><code>object_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### Resize {#File2.Resize}

<p>Shrinks or grows the file size to 'length' bytes.</p>
<p>If file size is reduced by this operation, the extra trailing data'
is discarded.
If file size is increased by this operation, the extended area appears
as if it was zeroed.</p>
<p>This method requires the <a class='link' href='#Rights.WRITE_BYTES'>Rights.WRITE_BYTES</a> right.</p>


#### Request {#File2.Resize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#File2.Resize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#File2_Resize_Result'>File2_Resize_Result</a></code>
            </td>
        </tr></table>

### Seek2 {#File2.Seek2}

<p>Moves the offset at which the next invocation of <a class='link' href='#Read'>Read</a> or <a class='link' href='#Write'>Write</a>
will occur. The seek offset is specific to each file connection.</p>
<ul>
<li>request <code>origin</code> the reference point where <code>offset</code> will be based on.</li>
<li>request <code>offset</code> the number of bytes to seek.</li>
</ul>
<ul>
<li>response <code>offset_from_start</code> the adjusted seek offset, from the start
of the file.</li>
</ul>
<p>This method does not require any rights.</p>


#### Request {#File2.Seek2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>origin</code></td>
            <td>
                <code><a class='link' href='#SeekOrigin'>SeekOrigin</a></code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response {#File2.Seek2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#File2_Seek2_Result'>File2_Seek2_Result</a></code>
            </td>
        </tr></table>

### Sync2 {#File2.Sync2}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method will return when the filesystem server has flushed the
relevant updates to the underlying media, but does not guarantee the
underlying media has persisted the information, nor that any information
is committed to hardware. Clients may use <code>Sync</code> to ensure ordering
between operations.</p>
<p>This method does not require any rights.</p>


#### Request {#File2.Sync2_Request}
&lt;EMPTY&gt;


#### Response {#File2.Sync2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Sync2_Result'>Node2_Sync2_Result</a></code>
            </td>
        </tr></table>

### UpdateAttributes {#File2.UpdateAttributes}

<p>Updates information about the node.</p>
<ul>
<li><code>attributes</code> the presence of a table field in <code>attributes</code> indicates
the intent to update the corresponding attribute.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.UPDATE_ATTRIBUTES'>Rights.UPDATE_ATTRIBUTES</a> right.</p>


#### Request {#File2.UpdateAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes2'>NodeAttributes2</a></code>
            </td>
        </tr></table>


#### Response {#File2.UpdateAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_UpdateAttributes_Result'>Node2_UpdateAttributes_Result</a></code>
            </td>
        </tr></table>

### Write2 {#File2.Write2}

<p>Writes data at the seek offset.
The seek offset is moved forward by the number of bytes written.
If the file is in append mode, the seek offset is first set to the end
of the file, followed by the write, in one atomic step.</p>
<p>The file size may grow if the seek offset plus <code>data.length</code> is beyond
the current end of file.</p>
<ul>
<li>request <code>data</code> the byte buffer to write to the file.</li>
</ul>
<ul>
<li>response <code>actual_count</code> the number of bytes written.</li>
</ul>
<h2>Invariants</h2>
<ul>
<li>The returned <code>actual_count</code> will never be greater than <code>data.length</code>.</li>
<li>If the server is unable to write all the data due to e.g. not enough
space, <code>actual_count</code> may be less than <code>data.length</code>.</li>
<li>If <code>data.length</code> is zero, the server should perform all the checks
ensuring write access without mutating the file. The seek offset
is still updated if in append mode.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.WRITE_BYTES'>Rights.WRITE_BYTES</a> right.</p>


#### Request {#File2.Write2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#Transfer'>Transfer</a></code>
            </td>
        </tr></table>


#### Response {#File2.Write2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#File2_Write2_Result'>File2_Write2_Result</a></code>
            </td>
        </tr></table>

### WriteAt2 {#File2.WriteAt2}

<p>Writes data at the provided offset.
Does not affect the seek offset.</p>
<p>The file size may grow if <code>offset</code> plus <code>data.length</code> is past the
current end of file.</p>
<ul>
<li>request <code>data</code> the byte buffer to write to the file.</li>
<li>request <code>offset</code> the offset from start of the file to begin writing.</li>
</ul>
<ul>
<li>response <code>actual_count</code> the number of bytes written.</li>
</ul>
<h2>Invariants</h2>
<ul>
<li>The returned <code>actual_count</code> will never be greater than <code>data.length</code>.</li>
<li>If the server is unable to write all the data due to e.g. not enough
space, <code>actual_count</code> may be less than <code>data.length</code>.</li>
<li>If <code>data.length</code> is zero, the server should perform all the checks
ensuring write access without mutating the file.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.WRITE_BYTES'>Rights.WRITE_BYTES</a> right.</p>


#### Request {#File2.WriteAt2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#Transfer'>Transfer</a></code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#File2.WriteAt2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#File2_WriteAt2_Result'>File2_WriteAt2_Result</a></code>
            </td>
        </tr></table>

## Inotifier {#Inotifier}
*Defined in [fuchsia.io/inotify.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/inotify.fidl;l=12)*

<p>Inotifier implements the linux Inotify functionality.
It provides a mechanism for monitoring filesystem
events.  Inotify can be used to monitor individual files, or to
monitor directories.  When a directory is monitored, inotify will
return events for the directory itself, and for files inside the
directory.</p>


## Memory {#Memory}
*Defined in [fuchsia.io/memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/memory.fidl;l=12)*

<p>A file-like node backed by a VMO.
No memory-specific methods are provided by this protocol.
The client should access it via the the <a class='link' href='#MemoryInfo.buffer'>MemoryInfo.buffer</a> object in
<a class='link' href='#Representation'>Representation</a>.</p>


### Close2 {#Memory.Close2}

<p>Terminates the connection to the node.</p>
<p>After calling <code>Close</code>, the client must not send any other requests.
The result of <code>Close</code> arrives as an epitaph, where the channel is closed
by the server upon processing this operation.</p>
<p>Closing the client end of the channel should be semantically equivalent
to calling <code>Close</code> without monitoring the status epitaph.</p>
<p>This method does not require any rights.</p>


#### Request {#Memory.Close2_Request}
&lt;EMPTY&gt;


#### Response {#Memory.Close2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Close2_Result'>Node2_Close2_Result</a></code>
            </td>
        </tr></table>

### Describe2 {#Memory.Describe2}

<p>Returns extra connection information and auxiliary handles.</p>
<ul>
<li><code>query</code> specifies the fields in <code>ConnectionInfo</code> that the caller is
interested in.</li>
</ul>
<ul>
<li><code>info</code> see <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.</li>
</ul>
<p>When all known bits in <code>query</code> are set, the return value matches
the one from <a class='link' href='#OnConnectionInfo'>OnConnectionInfo</a>, as if the caller requested that event
using <a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>.</p>
<p>If the <code>Describe</code> operation fails, the connection is closed with the
associated error.</p>
<p>This method does not require any rights.</p>


#### Request {#Memory.Describe2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfoQuery'>ConnectionInfoQuery</a></code>
            </td>
        </tr></table>


#### Response {#Memory.Describe2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### GetAttributes {#Memory.GetAttributes}

<p>Acquires information about the node.</p>
<p>The attributes of a node should be stable, independent of the
specific protocol used to access it.</p>
<ul>
<li><code>query</code> a bit-mask specifying which attributes to fetch. The server
should not return more than necessary.</li>
</ul>
<ul>
<li><code>attributes</code> the returned attributes.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.GET_ATTRIBUTES'>Rights.GET_ATTRIBUTES</a> right.</p>


#### Request {#Memory.GetAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#NodeAttributesQuery'>NodeAttributesQuery</a></code>
            </td>
        </tr></table>


#### Response {#Memory.GetAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetAttributes_Result'>Node2_GetAttributes_Result</a></code>
            </td>
        </tr></table>

### GetToken2 {#Memory.GetToken2}

<p>Acquires a token which can be used to identify this connection at
a later point in time.</p>
<p>This method does not require any rights. Note that the token identifies
the connection, hence carries the rights information on this connection.</p>


#### Request {#Memory.GetToken2_Request}
&lt;EMPTY&gt;


#### Response {#Memory.GetToken2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetToken2_Result'>Node2_GetToken2_Result</a></code>
            </td>
        </tr></table>

### OnConnectionInfo {#Memory.OnConnectionInfo}

<p>An event produced eagerly by the server if requested by
<a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>. This event will be the
first message from the server, and is sent exactly once.</p>
<ul>
<li><code>info</code> See <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.
All members should be present.</li>
</ul>
<p>Different from <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OnOpen'>OnOpen</a>, an error during open/reopen is
always manifested as an epitaph.</p>




#### Response {#Memory.OnConnectionInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### Reopen {#Memory.Reopen}

<p>Creates another connection to the same node.</p>
<ul>
<li><code>options</code> options applicable to both <code>Open</code> and <code>Reopen</code>,
including negotiating protocol and restricting rights.
See <a class='link' href='#ConnectionOptions'>ConnectionOptions</a>.</li>
<li><code>object_request</code> is the server end of a channel created for the new
connection. The caller may proceed to send messages on the
corresponding client end right away.</li>
</ul>
<p>For files, the cloned connection and the original connection have
independent seek offsets.</p>


#### Request {#Memory.Reopen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr><tr>
            <td><code>object_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### Sync2 {#Memory.Sync2}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method will return when the filesystem server has flushed the
relevant updates to the underlying media, but does not guarantee the
underlying media has persisted the information, nor that any information
is committed to hardware. Clients may use <code>Sync</code> to ensure ordering
between operations.</p>
<p>This method does not require any rights.</p>


#### Request {#Memory.Sync2_Request}
&lt;EMPTY&gt;


#### Response {#Memory.Sync2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Sync2_Result'>Node2_Sync2_Result</a></code>
            </td>
        </tr></table>

### UpdateAttributes {#Memory.UpdateAttributes}

<p>Updates information about the node.</p>
<ul>
<li><code>attributes</code> the presence of a table field in <code>attributes</code> indicates
the intent to update the corresponding attribute.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.UPDATE_ATTRIBUTES'>Rights.UPDATE_ATTRIBUTES</a> right.</p>


#### Request {#Memory.UpdateAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes2'>NodeAttributes2</a></code>
            </td>
        </tr></table>


#### Response {#Memory.UpdateAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_UpdateAttributes_Result'>Node2_UpdateAttributes_Result</a></code>
            </td>
        </tr></table>

## Node {#Node}
*Defined in [fuchsia.io/node.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node.fidl;l=152)*



### Clone {#Node.Clone}

<p>Create another connection to the same remote object.</p>
<p><code>flags</code> may be any of:</p>
<ul>
<li><code>OPEN_RIGHT_*</code></li>
<li><code>OPEN_FLAG_APPEND</code></li>
<li><code>OPEN_FLAG_NO_REMOTE</code></li>
<li><code>OPEN_FLAG_DESCRIBE</code></li>
<li><code>CLONE_FLAG_SAME_RIGHTS</code></li>
</ul>
<p>All other flags are ignored.</p>
<p>The <code>OPEN_RIGHT_*</code> bits in <code>flags</code> request corresponding rights over the resulting
cloned object.
The cloned object must have rights less than or equal to the original object, otherwise
returns <code>ZX_ERR_ACCESS_DENIED</code>.
Alternatively, pass <code>CLONE_FLAG_SAME_RIGHTS</code> to inherit the rights on the source connection.
It is invalid to pass any of the <code>OPEN_RIGHT_*</code> flags together with
<code>CLONE_FLAG_SAME_RIGHTS</code>.</p>


#### Request {#Node.Clone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>object</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Node'>Node</a>&gt;</code>
            </td>
        </tr></table>



### Close {#Node.Close}

<p>Terminates connection with object.</p>
<p>This method does not require any rights.</p>


#### Request {#Node.Close_Request}
&lt;EMPTY&gt;


#### Response {#Node.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Close2 {#Node.Close2}

<p>Terminates the connection to the node.</p>
<p>After calling <code>Close</code>, the client must not send any other requests.
The result of <code>Close</code> arrives as an epitaph, where the channel is closed
by the server upon processing this operation.</p>
<p>Closing the client end of the channel should be semantically equivalent
to calling <code>Close</code> without monitoring the status epitaph.</p>
<p>This method does not require any rights.</p>


#### Request {#Node.Close2_Request}
&lt;EMPTY&gt;


#### Response {#Node.Close2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Close2_Result'>Node2_Close2_Result</a></code>
            </td>
        </tr></table>

### Describe {#Node.Describe}

<p>Returns extra information about the type of the object.
If the <code>Describe</code> operation fails, the connection is closed.</p>
<p>This method does not require any rights.</p>


#### Request {#Node.Describe_Request}
&lt;EMPTY&gt;


#### Response {#Node.Describe_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#NodeInfo'>NodeInfo</a></code>
            </td>
        </tr></table>

### Describe2 {#Node.Describe2}

<p>Returns extra connection information and auxiliary handles.</p>
<ul>
<li><code>query</code> specifies the fields in <code>ConnectionInfo</code> that the caller is
interested in.</li>
</ul>
<ul>
<li><code>info</code> see <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.</li>
</ul>
<p>When all known bits in <code>query</code> are set, the return value matches
the one from <a class='link' href='#OnConnectionInfo'>OnConnectionInfo</a>, as if the caller requested that event
using <a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>.</p>
<p>If the <code>Describe</code> operation fails, the connection is closed with the
associated error.</p>
<p>This method does not require any rights.</p>


#### Request {#Node.Describe2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfoQuery'>ConnectionInfoQuery</a></code>
            </td>
        </tr></table>


#### Response {#Node.Describe2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### GetAttr {#Node.GetAttr}

<p>Acquires information about the node.</p>
<p>This method does not require any rights.</p>


#### Request {#Node.GetAttr_Request}
&lt;EMPTY&gt;


#### Response {#Node.GetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes'>NodeAttributes</a></code>
            </td>
        </tr></table>

### GetAttributes {#Node.GetAttributes}

<p>Acquires information about the node.</p>
<p>The attributes of a node should be stable, independent of the
specific protocol used to access it.</p>
<ul>
<li><code>query</code> a bit-mask specifying which attributes to fetch. The server
should not return more than necessary.</li>
</ul>
<ul>
<li><code>attributes</code> the returned attributes.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.GET_ATTRIBUTES'>Rights.GET_ATTRIBUTES</a> right.</p>


#### Request {#Node.GetAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#NodeAttributesQuery'>NodeAttributesQuery</a></code>
            </td>
        </tr></table>


#### Response {#Node.GetAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetAttributes_Result'>Node2_GetAttributes_Result</a></code>
            </td>
        </tr></table>

### GetToken2 {#Node.GetToken2}

<p>Acquires a token which can be used to identify this connection at
a later point in time.</p>
<p>This method does not require any rights. Note that the token identifies
the connection, hence carries the rights information on this connection.</p>


#### Request {#Node.GetToken2_Request}
&lt;EMPTY&gt;


#### Response {#Node.GetToken2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetToken2_Result'>Node2_GetToken2_Result</a></code>
            </td>
        </tr></table>

### IoToIo2Placeholder {#Node.IoToIo2Placeholder}

<p>This message should never be sent or received.</p>
<p>This declaration exists to let keep the Rust bindings compiling as we add and remove
transitional elements from the fuchsia.io protocols. Without this declaration, the
users of the Rust bindings fail to compile when there aren't any transitional protocol
elements.</p>
<p><b>DEPRECATED </b></p>

#### Request {#Node.IoToIo2Placeholder_Request}
&lt;EMPTY&gt;



### NodeGetFlags {#Node.NodeGetFlags}

<p>Acquires the <code>Directory.Open</code> rights and flags used to access this file.</p>
<p>This method does not require any rights.
This method has the same functionality as GetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#Node.NodeGetFlags_Request}
&lt;EMPTY&gt;


#### Response {#Node.NodeGetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### NodeSetFlags {#Node.NodeSetFlags}

<p>Changes the <code>Directory.Open</code> flags used to access the file.
Supported flags which can be turned on / off:</p>
<ul>
<li><code>OPEN_FLAG_APPEND</code></li>
</ul>
<p>This method does not require any rights.
This method has the same functionality as SetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#Node.NodeSetFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Node.NodeSetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### OnConnectionInfo {#Node.OnConnectionInfo}

<p>An event produced eagerly by the server if requested by
<a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>. This event will be the
first message from the server, and is sent exactly once.</p>
<ul>
<li><code>info</code> See <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.
All members should be present.</li>
</ul>
<p>Different from <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OnOpen'>OnOpen</a>, an error during open/reopen is
always manifested as an epitaph.</p>




#### Response {#Node.OnConnectionInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### OnOpen {#Node.OnOpen}

<p>An event produced eagerly by a FIDL server if requested by <code>OPEN_FLAG_DESCRIBE</code>.</p>
<p>Indicates the success or failure of the open operation, and optionally describes the
object. If the status is <code>ZX_OK</code>, <code>info</code> contains descriptive information about the object
(the same as would be returned by <code>Describe</code>).</p>




#### Response {#Node.OnOpen_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#NodeInfo'>NodeInfo</a>?</code>
            </td>
        </tr></table>

### QueryFilesystem {#Node.QueryFilesystem}

<p>Query the filesystem for filesystem-specific information.</p>


#### Request {#Node.QueryFilesystem_Request}
&lt;EMPTY&gt;


#### Response {#Node.QueryFilesystem_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#FilesystemInfo'>FilesystemInfo</a>?</code>
            </td>
        </tr></table>

### Reopen {#Node.Reopen}

<p>Creates another connection to the same node.</p>
<ul>
<li><code>options</code> options applicable to both <code>Open</code> and <code>Reopen</code>,
including negotiating protocol and restricting rights.
See <a class='link' href='#ConnectionOptions'>ConnectionOptions</a>.</li>
<li><code>object_request</code> is the server end of a channel created for the new
connection. The caller may proceed to send messages on the
corresponding client end right away.</li>
</ul>
<p>For files, the cloned connection and the original connection have
independent seek offsets.</p>


#### Request {#Node.Reopen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr><tr>
            <td><code>object_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### SetAttr {#Node.SetAttr}

<p>Updates information about the node.
<code>flags</code> may be any of <code>NODE_ATTRIBUTE_FLAG_*</code>.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#Node.SetAttr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes'>NodeAttributes</a></code>
            </td>
        </tr></table>


#### Response {#Node.SetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Sync {#Node.Sync}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method does not require any rights.</p>


#### Request {#Node.Sync_Request}
&lt;EMPTY&gt;


#### Response {#Node.Sync_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Sync2 {#Node.Sync2}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method will return when the filesystem server has flushed the
relevant updates to the underlying media, but does not guarantee the
underlying media has persisted the information, nor that any information
is committed to hardware. Clients may use <code>Sync</code> to ensure ordering
between operations.</p>
<p>This method does not require any rights.</p>


#### Request {#Node.Sync2_Request}
&lt;EMPTY&gt;


#### Response {#Node.Sync2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Sync2_Result'>Node2_Sync2_Result</a></code>
            </td>
        </tr></table>

### UpdateAttributes {#Node.UpdateAttributes}

<p>Updates information about the node.</p>
<ul>
<li><code>attributes</code> the presence of a table field in <code>attributes</code> indicates
the intent to update the corresponding attribute.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.UPDATE_ATTRIBUTES'>Rights.UPDATE_ATTRIBUTES</a> right.</p>


#### Request {#Node.UpdateAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes2'>NodeAttributes2</a></code>
            </td>
        </tr></table>


#### Response {#Node.UpdateAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_UpdateAttributes_Result'>Node2_UpdateAttributes_Result</a></code>
            </td>
        </tr></table>

## Node1 {#Node1}
*Defined in [fuchsia.io/node.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node.fidl;l=158)*

<p>Node defines the minimal interface for entities which can be accessed in a filesystem.</p>


### Clone {#Node1.Clone}

<p>Create another connection to the same remote object.</p>
<p><code>flags</code> may be any of:</p>
<ul>
<li><code>OPEN_RIGHT_*</code></li>
<li><code>OPEN_FLAG_APPEND</code></li>
<li><code>OPEN_FLAG_NO_REMOTE</code></li>
<li><code>OPEN_FLAG_DESCRIBE</code></li>
<li><code>CLONE_FLAG_SAME_RIGHTS</code></li>
</ul>
<p>All other flags are ignored.</p>
<p>The <code>OPEN_RIGHT_*</code> bits in <code>flags</code> request corresponding rights over the resulting
cloned object.
The cloned object must have rights less than or equal to the original object, otherwise
returns <code>ZX_ERR_ACCESS_DENIED</code>.
Alternatively, pass <code>CLONE_FLAG_SAME_RIGHTS</code> to inherit the rights on the source connection.
It is invalid to pass any of the <code>OPEN_RIGHT_*</code> flags together with
<code>CLONE_FLAG_SAME_RIGHTS</code>.</p>


#### Request {#Node1.Clone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>object</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Node'>Node</a>&gt;</code>
            </td>
        </tr></table>



### Close {#Node1.Close}

<p>Terminates connection with object.</p>
<p>This method does not require any rights.</p>


#### Request {#Node1.Close_Request}
&lt;EMPTY&gt;


#### Response {#Node1.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Close2 {#Node1.Close2}

<p>Terminates the connection to the node.</p>
<p>After calling <code>Close</code>, the client must not send any other requests.
The result of <code>Close</code> arrives as an epitaph, where the channel is closed
by the server upon processing this operation.</p>
<p>Closing the client end of the channel should be semantically equivalent
to calling <code>Close</code> without monitoring the status epitaph.</p>
<p>This method does not require any rights.</p>


#### Request {#Node1.Close2_Request}
&lt;EMPTY&gt;


#### Response {#Node1.Close2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Close2_Result'>Node2_Close2_Result</a></code>
            </td>
        </tr></table>

### Describe {#Node1.Describe}

<p>Returns extra information about the type of the object.
If the <code>Describe</code> operation fails, the connection is closed.</p>
<p>This method does not require any rights.</p>


#### Request {#Node1.Describe_Request}
&lt;EMPTY&gt;


#### Response {#Node1.Describe_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#NodeInfo'>NodeInfo</a></code>
            </td>
        </tr></table>

### Describe2 {#Node1.Describe2}

<p>Returns extra connection information and auxiliary handles.</p>
<ul>
<li><code>query</code> specifies the fields in <code>ConnectionInfo</code> that the caller is
interested in.</li>
</ul>
<ul>
<li><code>info</code> see <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.</li>
</ul>
<p>When all known bits in <code>query</code> are set, the return value matches
the one from <a class='link' href='#OnConnectionInfo'>OnConnectionInfo</a>, as if the caller requested that event
using <a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>.</p>
<p>If the <code>Describe</code> operation fails, the connection is closed with the
associated error.</p>
<p>This method does not require any rights.</p>


#### Request {#Node1.Describe2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfoQuery'>ConnectionInfoQuery</a></code>
            </td>
        </tr></table>


#### Response {#Node1.Describe2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### GetAttr {#Node1.GetAttr}

<p>Acquires information about the node.</p>
<p>This method does not require any rights.</p>


#### Request {#Node1.GetAttr_Request}
&lt;EMPTY&gt;


#### Response {#Node1.GetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes'>NodeAttributes</a></code>
            </td>
        </tr></table>

### GetAttributes {#Node1.GetAttributes}

<p>Acquires information about the node.</p>
<p>The attributes of a node should be stable, independent of the
specific protocol used to access it.</p>
<ul>
<li><code>query</code> a bit-mask specifying which attributes to fetch. The server
should not return more than necessary.</li>
</ul>
<ul>
<li><code>attributes</code> the returned attributes.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.GET_ATTRIBUTES'>Rights.GET_ATTRIBUTES</a> right.</p>


#### Request {#Node1.GetAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#NodeAttributesQuery'>NodeAttributesQuery</a></code>
            </td>
        </tr></table>


#### Response {#Node1.GetAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetAttributes_Result'>Node2_GetAttributes_Result</a></code>
            </td>
        </tr></table>

### GetToken2 {#Node1.GetToken2}

<p>Acquires a token which can be used to identify this connection at
a later point in time.</p>
<p>This method does not require any rights. Note that the token identifies
the connection, hence carries the rights information on this connection.</p>


#### Request {#Node1.GetToken2_Request}
&lt;EMPTY&gt;


#### Response {#Node1.GetToken2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetToken2_Result'>Node2_GetToken2_Result</a></code>
            </td>
        </tr></table>

### IoToIo2Placeholder {#Node1.IoToIo2Placeholder}

<p>This message should never be sent or received.</p>
<p>This declaration exists to let keep the Rust bindings compiling as we add and remove
transitional elements from the fuchsia.io protocols. Without this declaration, the
users of the Rust bindings fail to compile when there aren't any transitional protocol
elements.</p>
<p><b>DEPRECATED </b></p>

#### Request {#Node1.IoToIo2Placeholder_Request}
&lt;EMPTY&gt;



### NodeGetFlags {#Node1.NodeGetFlags}

<p>Acquires the <code>Directory.Open</code> rights and flags used to access this file.</p>
<p>This method does not require any rights.
This method has the same functionality as GetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#Node1.NodeGetFlags_Request}
&lt;EMPTY&gt;


#### Response {#Node1.NodeGetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### NodeSetFlags {#Node1.NodeSetFlags}

<p>Changes the <code>Directory.Open</code> flags used to access the file.
Supported flags which can be turned on / off:</p>
<ul>
<li><code>OPEN_FLAG_APPEND</code></li>
</ul>
<p>This method does not require any rights.
This method has the same functionality as SetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#Node1.NodeSetFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Node1.NodeSetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### OnConnectionInfo {#Node1.OnConnectionInfo}

<p>An event produced eagerly by the server if requested by
<a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>. This event will be the
first message from the server, and is sent exactly once.</p>
<ul>
<li><code>info</code> See <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.
All members should be present.</li>
</ul>
<p>Different from <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OnOpen'>OnOpen</a>, an error during open/reopen is
always manifested as an epitaph.</p>




#### Response {#Node1.OnConnectionInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### OnOpen {#Node1.OnOpen}

<p>An event produced eagerly by a FIDL server if requested by <code>OPEN_FLAG_DESCRIBE</code>.</p>
<p>Indicates the success or failure of the open operation, and optionally describes the
object. If the status is <code>ZX_OK</code>, <code>info</code> contains descriptive information about the object
(the same as would be returned by <code>Describe</code>).</p>




#### Response {#Node1.OnOpen_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#NodeInfo'>NodeInfo</a>?</code>
            </td>
        </tr></table>

### QueryFilesystem {#Node1.QueryFilesystem}

<p>Query the filesystem for filesystem-specific information.</p>


#### Request {#Node1.QueryFilesystem_Request}
&lt;EMPTY&gt;


#### Response {#Node1.QueryFilesystem_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#FilesystemInfo'>FilesystemInfo</a>?</code>
            </td>
        </tr></table>

### Reopen {#Node1.Reopen}

<p>Creates another connection to the same node.</p>
<ul>
<li><code>options</code> options applicable to both <code>Open</code> and <code>Reopen</code>,
including negotiating protocol and restricting rights.
See <a class='link' href='#ConnectionOptions'>ConnectionOptions</a>.</li>
<li><code>object_request</code> is the server end of a channel created for the new
connection. The caller may proceed to send messages on the
corresponding client end right away.</li>
</ul>
<p>For files, the cloned connection and the original connection have
independent seek offsets.</p>


#### Request {#Node1.Reopen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr><tr>
            <td><code>object_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### SetAttr {#Node1.SetAttr}

<p>Updates information about the node.
<code>flags</code> may be any of <code>NODE_ATTRIBUTE_FLAG_*</code>.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#Node1.SetAttr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes'>NodeAttributes</a></code>
            </td>
        </tr></table>


#### Response {#Node1.SetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Sync {#Node1.Sync}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method does not require any rights.</p>


#### Request {#Node1.Sync_Request}
&lt;EMPTY&gt;


#### Response {#Node1.Sync_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Sync2 {#Node1.Sync2}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method will return when the filesystem server has flushed the
relevant updates to the underlying media, but does not guarantee the
underlying media has persisted the information, nor that any information
is committed to hardware. Clients may use <code>Sync</code> to ensure ordering
between operations.</p>
<p>This method does not require any rights.</p>


#### Request {#Node1.Sync2_Request}
&lt;EMPTY&gt;


#### Response {#Node1.Sync2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Sync2_Result'>Node2_Sync2_Result</a></code>
            </td>
        </tr></table>

### UpdateAttributes {#Node1.UpdateAttributes}

<p>Updates information about the node.</p>
<ul>
<li><code>attributes</code> the presence of a table field in <code>attributes</code> indicates
the intent to update the corresponding attribute.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.UPDATE_ATTRIBUTES'>Rights.UPDATE_ATTRIBUTES</a> right.</p>


#### Request {#Node1.UpdateAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes2'>NodeAttributes2</a></code>
            </td>
        </tr></table>


#### Response {#Node1.UpdateAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_UpdateAttributes_Result'>Node2_UpdateAttributes_Result</a></code>
            </td>
        </tr></table>

## Node2 {#Node2}
*Defined in [fuchsia.io/node2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node2.fidl;l=10)*

<p>Node defines the minimal protocol for entities which can be accessed
in a filesystem.</p>


### Close2 {#Node2.Close2}

<p>Terminates the connection to the node.</p>
<p>After calling <code>Close</code>, the client must not send any other requests.
The result of <code>Close</code> arrives as an epitaph, where the channel is closed
by the server upon processing this operation.</p>
<p>Closing the client end of the channel should be semantically equivalent
to calling <code>Close</code> without monitoring the status epitaph.</p>
<p>This method does not require any rights.</p>


#### Request {#Node2.Close2_Request}
&lt;EMPTY&gt;


#### Response {#Node2.Close2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Close2_Result'>Node2_Close2_Result</a></code>
            </td>
        </tr></table>

### Describe2 {#Node2.Describe2}

<p>Returns extra connection information and auxiliary handles.</p>
<ul>
<li><code>query</code> specifies the fields in <code>ConnectionInfo</code> that the caller is
interested in.</li>
</ul>
<ul>
<li><code>info</code> see <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.</li>
</ul>
<p>When all known bits in <code>query</code> are set, the return value matches
the one from <a class='link' href='#OnConnectionInfo'>OnConnectionInfo</a>, as if the caller requested that event
using <a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>.</p>
<p>If the <code>Describe</code> operation fails, the connection is closed with the
associated error.</p>
<p>This method does not require any rights.</p>


#### Request {#Node2.Describe2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfoQuery'>ConnectionInfoQuery</a></code>
            </td>
        </tr></table>


#### Response {#Node2.Describe2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### GetAttributes {#Node2.GetAttributes}

<p>Acquires information about the node.</p>
<p>The attributes of a node should be stable, independent of the
specific protocol used to access it.</p>
<ul>
<li><code>query</code> a bit-mask specifying which attributes to fetch. The server
should not return more than necessary.</li>
</ul>
<ul>
<li><code>attributes</code> the returned attributes.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.GET_ATTRIBUTES'>Rights.GET_ATTRIBUTES</a> right.</p>


#### Request {#Node2.GetAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#NodeAttributesQuery'>NodeAttributesQuery</a></code>
            </td>
        </tr></table>


#### Response {#Node2.GetAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetAttributes_Result'>Node2_GetAttributes_Result</a></code>
            </td>
        </tr></table>

### GetToken2 {#Node2.GetToken2}

<p>Acquires a token which can be used to identify this connection at
a later point in time.</p>
<p>This method does not require any rights. Note that the token identifies
the connection, hence carries the rights information on this connection.</p>


#### Request {#Node2.GetToken2_Request}
&lt;EMPTY&gt;


#### Response {#Node2.GetToken2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetToken2_Result'>Node2_GetToken2_Result</a></code>
            </td>
        </tr></table>

### OnConnectionInfo {#Node2.OnConnectionInfo}

<p>An event produced eagerly by the server if requested by
<a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>. This event will be the
first message from the server, and is sent exactly once.</p>
<ul>
<li><code>info</code> See <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.
All members should be present.</li>
</ul>
<p>Different from <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OnOpen'>OnOpen</a>, an error during open/reopen is
always manifested as an epitaph.</p>




#### Response {#Node2.OnConnectionInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### Reopen {#Node2.Reopen}

<p>Creates another connection to the same node.</p>
<ul>
<li><code>options</code> options applicable to both <code>Open</code> and <code>Reopen</code>,
including negotiating protocol and restricting rights.
See <a class='link' href='#ConnectionOptions'>ConnectionOptions</a>.</li>
<li><code>object_request</code> is the server end of a channel created for the new
connection. The caller may proceed to send messages on the
corresponding client end right away.</li>
</ul>
<p>For files, the cloned connection and the original connection have
independent seek offsets.</p>


#### Request {#Node2.Reopen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr><tr>
            <td><code>object_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### Sync2 {#Node2.Sync2}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method will return when the filesystem server has flushed the
relevant updates to the underlying media, but does not guarantee the
underlying media has persisted the information, nor that any information
is committed to hardware. Clients may use <code>Sync</code> to ensure ordering
between operations.</p>
<p>This method does not require any rights.</p>


#### Request {#Node2.Sync2_Request}
&lt;EMPTY&gt;


#### Response {#Node2.Sync2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Sync2_Result'>Node2_Sync2_Result</a></code>
            </td>
        </tr></table>

### UpdateAttributes {#Node2.UpdateAttributes}

<p>Updates information about the node.</p>
<ul>
<li><code>attributes</code> the presence of a table field in <code>attributes</code> indicates
the intent to update the corresponding attribute.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.UPDATE_ATTRIBUTES'>Rights.UPDATE_ATTRIBUTES</a> right.</p>


#### Request {#Node2.UpdateAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes2'>NodeAttributes2</a></code>
            </td>
        </tr></table>


#### Response {#Node2.UpdateAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_UpdateAttributes_Result'>Node2_UpdateAttributes_Result</a></code>
            </td>
        </tr></table>

## Pipe {#Pipe}
*Defined in [fuchsia.io/pipe.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/pipe.fidl;l=12)*

<p>A node for streaming unstructured data.
No pipe-specific methods are provided by this protocol. The client should
access the pipe via the socket object returned from the <code>PipeInfo</code> member
in <a class='link' href='#Representation'>Representation</a>.</p>


### Close2 {#Pipe.Close2}

<p>Terminates the connection to the node.</p>
<p>After calling <code>Close</code>, the client must not send any other requests.
The result of <code>Close</code> arrives as an epitaph, where the channel is closed
by the server upon processing this operation.</p>
<p>Closing the client end of the channel should be semantically equivalent
to calling <code>Close</code> without monitoring the status epitaph.</p>
<p>This method does not require any rights.</p>


#### Request {#Pipe.Close2_Request}
&lt;EMPTY&gt;


#### Response {#Pipe.Close2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Close2_Result'>Node2_Close2_Result</a></code>
            </td>
        </tr></table>

### Describe2 {#Pipe.Describe2}

<p>Returns extra connection information and auxiliary handles.</p>
<ul>
<li><code>query</code> specifies the fields in <code>ConnectionInfo</code> that the caller is
interested in.</li>
</ul>
<ul>
<li><code>info</code> see <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.</li>
</ul>
<p>When all known bits in <code>query</code> are set, the return value matches
the one from <a class='link' href='#OnConnectionInfo'>OnConnectionInfo</a>, as if the caller requested that event
using <a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>.</p>
<p>If the <code>Describe</code> operation fails, the connection is closed with the
associated error.</p>
<p>This method does not require any rights.</p>


#### Request {#Pipe.Describe2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfoQuery'>ConnectionInfoQuery</a></code>
            </td>
        </tr></table>


#### Response {#Pipe.Describe2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### GetAttributes {#Pipe.GetAttributes}

<p>Acquires information about the node.</p>
<p>The attributes of a node should be stable, independent of the
specific protocol used to access it.</p>
<ul>
<li><code>query</code> a bit-mask specifying which attributes to fetch. The server
should not return more than necessary.</li>
</ul>
<ul>
<li><code>attributes</code> the returned attributes.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.GET_ATTRIBUTES'>Rights.GET_ATTRIBUTES</a> right.</p>


#### Request {#Pipe.GetAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='#NodeAttributesQuery'>NodeAttributesQuery</a></code>
            </td>
        </tr></table>


#### Response {#Pipe.GetAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetAttributes_Result'>Node2_GetAttributes_Result</a></code>
            </td>
        </tr></table>

### GetToken2 {#Pipe.GetToken2}

<p>Acquires a token which can be used to identify this connection at
a later point in time.</p>
<p>This method does not require any rights. Note that the token identifies
the connection, hence carries the rights information on this connection.</p>


#### Request {#Pipe.GetToken2_Request}
&lt;EMPTY&gt;


#### Response {#Pipe.GetToken2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_GetToken2_Result'>Node2_GetToken2_Result</a></code>
            </td>
        </tr></table>

### OnConnectionInfo {#Pipe.OnConnectionInfo}

<p>An event produced eagerly by the server if requested by
<a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>. This event will be the
first message from the server, and is sent exactly once.</p>
<ul>
<li><code>info</code> See <a class='link' href='#ConnectionInfo'>ConnectionInfo</a> for details on the fields.
All members should be present.</li>
</ul>
<p>Different from <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OnOpen'>OnOpen</a>, an error during open/reopen is
always manifested as an epitaph.</p>




#### Response {#Pipe.OnConnectionInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### Reopen {#Pipe.Reopen}

<p>Creates another connection to the same node.</p>
<ul>
<li><code>options</code> options applicable to both <code>Open</code> and <code>Reopen</code>,
including negotiating protocol and restricting rights.
See <a class='link' href='#ConnectionOptions'>ConnectionOptions</a>.</li>
<li><code>object_request</code> is the server end of a channel created for the new
connection. The caller may proceed to send messages on the
corresponding client end right away.</li>
</ul>
<p>For files, the cloned connection and the original connection have
independent seek offsets.</p>


#### Request {#Pipe.Reopen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr><tr>
            <td><code>object_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### Sync2 {#Pipe.Sync2}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method will return when the filesystem server has flushed the
relevant updates to the underlying media, but does not guarantee the
underlying media has persisted the information, nor that any information
is committed to hardware. Clients may use <code>Sync</code> to ensure ordering
between operations.</p>
<p>This method does not require any rights.</p>


#### Request {#Pipe.Sync2_Request}
&lt;EMPTY&gt;


#### Response {#Pipe.Sync2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_Sync2_Result'>Node2_Sync2_Result</a></code>
            </td>
        </tr></table>

### UpdateAttributes {#Pipe.UpdateAttributes}

<p>Updates information about the node.</p>
<ul>
<li><code>attributes</code> the presence of a table field in <code>attributes</code> indicates
the intent to update the corresponding attribute.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.UPDATE_ATTRIBUTES'>Rights.UPDATE_ATTRIBUTES</a> right.</p>


#### Request {#Pipe.UpdateAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes2'>NodeAttributes2</a></code>
            </td>
        </tr></table>


#### Response {#Pipe.UpdateAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Node2_UpdateAttributes_Result'>Node2_UpdateAttributes_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### AdvisoryLockRange  {#AdvisoryLockRange data-text="AdvisoryLockRange"}
*Defined in [fuchsia.io/locking.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/locking.fidl;l=71)*

<p>A range within a file associated with an advisory lock.</p>
<p>The range can extend beyond the end of the file but cannot extend beyond
the beginning of the file.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AdvisoryLockRange.origin">
            <td><code>origin</code></td>
            <td>
                <code><a class='link' href='#SeekOrigin'>SeekOrigin</a></code>
            </td>
            <td><p>The location in the file from which <a class='link' href='#offset'>offset</a> is computed.</p>

</td>
            <td>No default</td>
        </tr><tr id="AdvisoryLockRange.offset">
            <td><code>offset</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>The start of the byte range, expressed as an offset from <a class='link' href='#origin'>origin</a>.
Cannot be negative if <a class='link' href='#origin'>origin</a> is <a class='link' href='#SeekOrigin.START'>SeekOrigin.START</a>.</p>

</td>
            <td>No default</td>
        </tr><tr id="AdvisoryLockRange.length">
            <td><code>length</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>The length of the byte range in bytes.</p>
<p>If the length is zero, then the byte range exends until the end of the
file, regardless of how large the file becomes.</p>
<p>If the length is negative, the byte range includes the bytes <code>offset</code> +
<code>length</code> up to, and including, <code>offset</code> - 1, provided this range does
not extend beyond the beginning of the file.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### AdvisoryLocking_AdvisoryLock_Response  {#AdvisoryLocking_AdvisoryLock_Response data-text="AdvisoryLocking_AdvisoryLock_Response"}
*Defined in [fuchsia.io/locking.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/locking.fidl;l=48)*




&lt;EMPTY&gt;

### DatagramSocket [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DatagramSocket data-text="DatagramSocket"}
*Defined in [fuchsia.io/node.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node.fidl;l=62)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocket.event">
            <td><code>event</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>See <a class='link' href='#fuchsia.posix.socket.DatagramSocket'>fuchsia.posix.socket.DatagramSocket</a> for details.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Device [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device data-text="Device"}
*Defined in [fuchsia.io/node.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node.fidl;l=49)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device.unused">
            <td><code>unused</code></td>
            <td>
                <code>handle&lt;eventpair&gt;?</code>
            </td>
            <td><p>An optional event which transmits information about a device's state.</p>
<p>The &quot;<code>DEVICE_SIGNAL_</code>&quot; values may be observed on this event.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Directory2_Link2_Response  {#Directory2_Link2_Response data-text="Directory2_Link2_Response"}
*Defined in [fuchsia.io/directory2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory2.fidl;l=161)*




&lt;EMPTY&gt;

### Directory2_Rename_Response  {#Directory2_Rename_Response data-text="Directory2_Rename_Response"}
*Defined in [fuchsia.io/directory2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory2.fidl;l=137)*




&lt;EMPTY&gt;

### Directory2_Unlink_Response  {#Directory2_Unlink_Response data-text="Directory2_Unlink_Response"}
*Defined in [fuchsia.io/directory2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory2.fidl;l=105)*




&lt;EMPTY&gt;

### DirectoryIterator_GetNext_Response  {#DirectoryIterator_GetNext_Response data-text="DirectoryIterator_GetNext_Response"}
*Defined in [fuchsia.io/directory-iterator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory-iterator.fidl;l=23)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DirectoryIterator_GetNext_Response.entries">
            <td><code>entries</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DirectoryEntry'>DirectoryEntry</a>&gt;[8192]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DirectoryObject  {#DirectoryObject data-text="DirectoryObject"}
*Defined in [fuchsia.io/node.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node.fidl;l=33)*




&lt;EMPTY&gt;

### File2_GetBackingMemory_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#File2_GetBackingMemory_Response data-text="File2_GetBackingMemory_Response"}
*Defined in [fuchsia.io/file2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=180)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="File2_GetBackingMemory_Response.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### File2_Read2_Response  {#File2_Read2_Response data-text="File2_Read2_Response"}
*Defined in [fuchsia.io/file2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=63)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="File2_Read2_Response.data">
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#Transfer'>Transfer</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### File2_ReadAt2_Response  {#File2_ReadAt2_Response data-text="File2_ReadAt2_Response"}
*Defined in [fuchsia.io/file2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=118)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="File2_ReadAt2_Response.data">
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#Transfer'>Transfer</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### File2_Resize_Response  {#File2_Resize_Response data-text="File2_Resize_Response"}
*Defined in [fuchsia.io/file2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=162)*




&lt;EMPTY&gt;

### File2_Seek2_Response  {#File2_Seek2_Response data-text="File2_Seek2_Response"}
*Defined in [fuchsia.io/file2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=37)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="File2_Seek2_Response.offset_from_start">
            <td><code>offset_from_start</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### File2_Write2_Response  {#File2_Write2_Response data-text="File2_Write2_Response"}
*Defined in [fuchsia.io/file2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=92)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="File2_Write2_Response.actual_count">
            <td><code>actual_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### File2_WriteAt2_Response  {#File2_WriteAt2_Response data-text="File2_WriteAt2_Response"}
*Defined in [fuchsia.io/file2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=146)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="File2_WriteAt2_Response.actual_count">
            <td><code>actual_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### FileObject [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#FileObject data-text="FileObject"}
*Defined in [fuchsia.io/node.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node.fidl;l=17)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FileObject.event">
            <td><code>event</code></td>
            <td>
                <code>handle&lt;event&gt;?</code>
            </td>
            <td><p>An optional event which transmits information about an object's readability
or writability. This event relays information about the underlying object, not
the capability granted to client: this event may be signalled &quot;readable&quot; on a
connection that does not have the capability to read.</p>
<p>The &quot;<code>FILE_SIGNAL_</code>&quot; values may be observed on this event.</p>

</td>
            <td>No default</td>
        </tr><tr id="FileObject.stream">
            <td><code>stream</code></td>
            <td>
                <code>handle&lt;stream&gt;?</code>
            </td>
            <td><p>A placeholder for future stream support.</p>
<p>Currently, servers are required not to send a handle in this field.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### FilesystemInfo  {#FilesystemInfo data-text="FilesystemInfo"}
*Defined in [fuchsia.io/node.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node.fidl;l=110)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FilesystemInfo.total_bytes">
            <td><code>total_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of data bytes which may be stored in a filesystem. This does not count
metadata or other filesystem overhead like block rounding.</p>

</td>
            <td>No default</td>
        </tr><tr id="FilesystemInfo.used_bytes">
            <td><code>used_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of data bytes which are in use by the filesystem. This does not count
metadata or other filesystem overhead like block rounding.</p>

</td>
            <td>No default</td>
        </tr><tr id="FilesystemInfo.total_nodes">
            <td><code>total_nodes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of nodes which may be stored in the filesystem.</p>

</td>
            <td>No default</td>
        </tr><tr id="FilesystemInfo.used_nodes">
            <td><code>used_nodes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of nodes used by the filesystem.</p>

</td>
            <td>No default</td>
        </tr><tr id="FilesystemInfo.free_shared_pool_bytes">
            <td><code>free_shared_pool_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The amount of additional space which may be allocated from the underlying volume manager.
If unsupported or there is no space for the filesystem to grow, this will be zero.</p>

</td>
            <td>No default</td>
        </tr><tr id="FilesystemInfo.fs_id">
            <td><code>fs_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>A unique identifier for this filesystem instance. Will not be preserved across reboots.</p>
<p>Implementors should create a kernel object (normally an event) and use its koid for the
filesystem ID. This koid guarantees uniqueness in the system.</p>

</td>
            <td>No default</td>
        </tr><tr id="FilesystemInfo.block_size">
            <td><code>block_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The size in bytes of a single filesystem block.</p>

</td>
            <td>No default</td>
        </tr><tr id="FilesystemInfo.max_filename_size">
            <td><code>max_filename_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The maximum length of a filesystem name.</p>

</td>
            <td>No default</td>
        </tr><tr id="FilesystemInfo.fs_type">
            <td><code>fs_type</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>A unique identifier for the type of the underlying filesystem. These constants are the
VFS_TYPE_* constants defined in zircon/device/vfs.h.</p>

</td>
            <td>No default</td>
        </tr><tr id="FilesystemInfo.padding">
            <td><code>padding</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="FilesystemInfo.name">
            <td><code>name</code></td>
            <td>
                <code>int8[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### IdleEvent  {#IdleEvent data-text="IdleEvent"}
*Defined in [fuchsia.io/directory-watcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory-watcher.fidl;l=67)*




&lt;EMPTY&gt;

### InotifyEvent  {#InotifyEvent data-text="InotifyEvent"}
*Defined in [fuchsia.io/inotify.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/inotify.fidl;l=50)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InotifyEvent.watch_descriptor">
            <td><code>watch_descriptor</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="InotifyEvent.mask">
            <td><code>mask</code></td>
            <td>
                <code><a class='link' href='#InotifyWatchMask'>InotifyWatchMask</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="InotifyEvent.cookie">
            <td><code>cookie</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="InotifyEvent.len">
            <td><code>len</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="InotifyEvent.filename">
            <td><code>filename</code></td>
            <td>
                <code><a class='link' href='#Path'>Path</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Node2_Close2_Response  {#Node2_Close2_Response data-text="Node2_Close2_Response"}
*Defined in [fuchsia.io/node2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node2.fidl;l=40)*




&lt;EMPTY&gt;

### Node2_GetAttributes_Response  {#Node2_GetAttributes_Response data-text="Node2_GetAttributes_Response"}
*Defined in [fuchsia.io/node2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node2.fidl;l=103)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Node2_GetAttributes_Response.attributes">
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#NodeAttributes2'>NodeAttributes2</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Node2_GetToken2_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Node2_GetToken2_Response data-text="Node2_GetToken2_Response"}
*Defined in [fuchsia.io/node2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node2.fidl;l=85)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Node2_GetToken2_Response.token">
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#Token'>Token</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Node2_Sync2_Response  {#Node2_Sync2_Response data-text="Node2_Sync2_Response"}
*Defined in [fuchsia.io/node2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node2.fidl;l=130)*




&lt;EMPTY&gt;

### Node2_UpdateAttributes_Response  {#Node2_UpdateAttributes_Response data-text="Node2_UpdateAttributes_Response"}
*Defined in [fuchsia.io/node2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node2.fidl;l=117)*




&lt;EMPTY&gt;

### NodeAttributes  {#NodeAttributes data-text="NodeAttributes"}
*Defined in [fuchsia.io/node.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node.fidl;l=91)*

<p>NodeAttributes defines generic information about a filesystem node.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NodeAttributes.mode">
            <td><code>mode</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Protection bits and node type information describe in 'mode'.</p>

</td>
            <td>No default</td>
        </tr><tr id="NodeAttributes.id">
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>A filesystem-unique ID.</p>

</td>
            <td>No default</td>
        </tr><tr id="NodeAttributes.content_size">
            <td><code>content_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Node size, in bytes.</p>

</td>
            <td>No default</td>
        </tr><tr id="NodeAttributes.storage_size">
            <td><code>storage_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Space needed to store node (possibly larger than size), in bytes.</p>

</td>
            <td>No default</td>
        </tr><tr id="NodeAttributes.link_count">
            <td><code>link_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Hard link count.</p>

</td>
            <td>No default</td>
        </tr><tr id="NodeAttributes.creation_time">
            <td><code>creation_time</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Time of creation (may be updated manually after creation) in ns since Unix epoch, UTC.</p>

</td>
            <td>No default</td>
        </tr><tr id="NodeAttributes.modification_time">
            <td><code>modification_time</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Time of last modification in ns since Unix epoch, UTC.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### PacketSocket [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PacketSocket data-text="PacketSocket"}
*Defined in [fuchsia.io/node.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node.fidl;l=79)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PacketSocket.event">
            <td><code>event</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>See <a class='link' href='#fuchsia.posix.socket.packet.Socket'>fuchsia.posix.socket.packet.Socket</a> for details.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### PipeObject [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PipeObject data-text="PipeObject"}
*Defined in [fuchsia.io/node.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node.fidl;l=36)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PipeObject.socket">
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### RawSocket [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RawSocket data-text="RawSocket"}
*Defined in [fuchsia.io/node.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node.fidl;l=73)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RawSocket.event">
            <td><code>event</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>See <a class='link' href='#fuchsia.posix.socket.raw.Socket'>fuchsia.posix.socket.raw.Socket</a> for details.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### RightsRequest  {#RightsRequest data-text="RightsRequest"}
*Defined in [fuchsia.io/connection-options.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/connection-options.fidl;l=127)*

<p>Options for requesting rights on the new connection. Because opening a
new connection may involve multiple hops through directory proxies,
we require the client to set an upper bound and lower bound on the
rights request, and intermediate proxies to refine these bounds.</p>
<p>The rights manipulation should be implemented mechanically
without knowledge of any specific rights, and servers should propagate
unknown bits members, to gracefully handle future rights extensions.</p>
<h2>Implementation Notes</h2>
<p>It could be common for a client to request an exact set of rights.
We recommend client libraries to define a helper function like follows:</p>
<pre><code>fn Exact(exact_rights: Rights) -&gt; RightsRequest {
    RightsRequest {
        at_most: exact_rights,
        at_least: exact_rights,
        resolution: RightsResolution.MAXIMIZE,
    }
}
</code></pre>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RightsRequest.at_most">
            <td><code>at_most</code></td>
            <td>
                <code><a class='link' href='#Rights'>Rights</a></code>
            </td>
            <td><p>Sets an upper bound on the resulting rights. The exact rights will
depend on <code>resolution</code>.</p>
<h2>Implementation Notes</h2>
<p>When a directory proxy encounters this variant, it should compute the
intersection between this and the rights on the connection where it
received the request, to shrink the rights.</p>
<ul>
<li>If the intersection is empty, or not a superset of <code>at_least</code>,
the proxy should close <code>object_request</code> with the
<code>ZX_ERR_ACCESS_DENIED</code> epitaph.</li>
<li>Otherwise, the proxy should forward the <code>Open</code> call as usual,
but update <code>at_most</code> with the shrunk rights.</li>
</ul>

</td>
            <td>No default</td>
        </tr><tr id="RightsRequest.at_least">
            <td><code>at_least</code></td>
            <td>
                <code><a class='link' href='#Rights'>Rights</a></code>
            </td>
            <td><p>Sets a lower bound on the resulting rights. The exact rights will
depend on <code>resolution</code>.</p>
<ul>
<li>During <a class='link' href='#Directory.Open'>Directory.Open</a>, you may only specify the same rights as
what the directory connection already has, or a subset of those.</li>
<li>During <a class='link' href='#Node.Reopen'>Node.Reopen</a>, similarly, you may only specify the same or
a subset of rights possessed by the original connection.</li>
<li>Exceeding those rights causes <code>object_request</code> to be closed with a
<code>ZX_ERR_ACCESS_DENIED</code> epitaph.</li>
</ul>
<p>Therefore there are these invariants which should be maintained:</p>
<pre><code>at_most ⊋ {}
at_most ⊃ at_least
rights_on_connection_where_open_is_received ⊋ {}
rights_on_connection_where_open_is_received ⊃ at_least
</code></pre>
<p>using the superset (<code>⊃</code>), proper superset (<code>⊋</code>),
and empty set (<code>{}</code>) notations.</p>

</td>
            <td>No default</td>
        </tr><tr id="RightsRequest.resolution">
            <td><code>resolution</code></td>
            <td>
                <code><a class='link' href='#RightsResolution'>RightsResolution</a></code>
            </td>
            <td><p>Controls how the rights on the new connection are computed from
<code>at_most</code> and <code>at_least</code>. See <a class='link' href='#RightsResolution'>RightsResolution</a>.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Service  {#Service data-text="Service"}
*Defined in [fuchsia.io/node.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node.fidl;l=14)*




&lt;EMPTY&gt;

### StreamSocket [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#StreamSocket data-text="StreamSocket"}
*Defined in [fuchsia.io/node.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node.fidl;l=68)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket.socket">
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Tty [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Tty data-text="Tty"}
*Defined in [fuchsia.io/node.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node.fidl;l=55)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Tty.event">
            <td><code>event</code></td>
            <td>
                <code>handle&lt;eventpair&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Vmofile [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Vmofile data-text="Vmofile"}
*Defined in [fuchsia.io/node.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node.fidl;l=41)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Vmofile.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>The VMO which backs this file.</p>

</td>
            <td>No default</td>
        </tr><tr id="Vmofile.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The index into <code>vmo</code> which represents the first byte of the file.</p>

</td>
            <td>No default</td>
        </tr><tr id="Vmofile.length">
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of bytes, starting at <code>offset</code>, which may be used to represent this file.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### WatchedEvent  {#WatchedEvent data-text="WatchedEvent"}
*Defined in [fuchsia.io/directory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=158)*

<p>WatchedEvent describes events returned from a DirectoryWatcher.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WatchedEvent.event">
            <td><code>event</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WatchedEvent.len">
            <td><code>len</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WatchedEvent.name">
            <td><code>name</code></td>
            <td>
                <code>vector&lt;uint8&gt;[255]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### AdvisoryLockType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AdvisoryLockType}
Type: <code>uint32</code>

*Defined in [fuchsia.io/locking.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/locking.fidl;l=54)*

<p>A type of advisory lock.</p>
<p>Used with <a class='link' href='#AdvisoryLocking.AdvisoryLock'>AdvisoryLocking.AdvisoryLock</a>.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AdvisoryLockType.READ">
            <td><h3 id="AdvisoryLockType.READ" class="add-link hide-from-toc">READ</h3></td>
            <td><code>1</code></td>
            <td><p>Zero or more connections can hold read locks on a file simultaneously.</p>

</td>
        </tr><tr id="AdvisoryLockType.WRITE">
            <td><h3 id="AdvisoryLockType.WRITE" class="add-link hide-from-toc">WRITE</h3></td>
            <td><code>2</code></td>
            <td><p>At most one connection can hold a write lock on a file simultaneously.
When a write lock is held on a file, no other types of locks can be held
on that file.</p>

</td>
        </tr><tr id="AdvisoryLockType.UNLOCK">
            <td><h3 id="AdvisoryLockType.UNLOCK" class="add-link hide-from-toc">UNLOCK</h3></td>
            <td><code>3</code></td>
            <td><p>The region specifies a region to be unlocked.</p>

</td>
        </tr></table>

### OpenMode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#OpenMode}
Type: <code>uint32</code>

*Defined in [fuchsia.io/directory2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory2.fidl;l=180)*

<p>Options related to node creation during <a class='link' href='#Directory.Open'>Directory.Open</a>.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="OpenMode.OPEN_EXISTING">
            <td><h3 id="OpenMode.OPEN_EXISTING" class="add-link hide-from-toc">OPEN_EXISTING</h3></td>
            <td><code>1</code></td>
            <td><p>Only succeed if the object exists.</p>

</td>
        </tr><tr id="OpenMode.MAYBE_CREATE">
            <td><h3 id="OpenMode.MAYBE_CREATE" class="add-link hide-from-toc">MAYBE_CREATE</h3></td>
            <td><code>2</code></td>
            <td><p>Create the object if it does not exist, otherwise open existing.
The check and the creation are performed in one atomic step.</p>

</td>
        </tr><tr id="OpenMode.ALWAYS_CREATE">
            <td><h3 id="OpenMode.ALWAYS_CREATE" class="add-link hide-from-toc">ALWAYS_CREATE</h3></td>
            <td><code>3</code></td>
            <td><p>Assert that the object does not exist, then create it.
The assertion and creation are performed in one atomic step.</p>

</td>
        </tr><tr id="OpenMode.OPEN_MOUNT_POINT">
            <td><h3 id="OpenMode.OPEN_MOUNT_POINT" class="add-link hide-from-toc">OPEN_MOUNT_POINT</h3></td>
            <td><code>268435456</code></td>
            <td><p>If the object is a mount point, open the local directory
instead of forwarding the request. The object must be a directory.</p>
<p>This option implies the behavior of <code>OPEN_EXISTING</code>.</p>
<p><b>DEPRECATED </b>- Mount points will be replaced by components.</p>
</td>
        </tr></table>

### RightsResolution [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RightsResolution}
Type: <code>uint32</code>

*Defined in [fuchsia.io/connection-options.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/connection-options.fidl;l=174)*

<p>When an <code>Open</code>/<code>Reopen</code> request reaches its final remote server, it should
assign rights on the new connection based on one of these modes.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RightsResolution.MAXIMIZE">
            <td><h3 id="RightsResolution.MAXIMIZE" class="add-link hide-from-toc">MAXIMIZE</h3></td>
            <td><code>1</code></td>
            <td><p>The rights will be the intersection between <a class='link' href='#RightsRequest.at_most'>RightsRequest.at_most</a>
and the connection where the <code>Open</code>/<code>Reopen</code> request was received,
closing <code>object_request</code> with <code>ZX_ERR_ACCESS_DENIED</code> if it is empty.</p>

</td>
        </tr><tr id="RightsResolution.POSIX">
            <td><h3 id="RightsResolution.POSIX" class="add-link hide-from-toc">POSIX</h3></td>
            <td><code>2</code></td>
            <td><p>The rights will be determined by the following rules:</p>
<ul>
<li>If the negotiated protocol on the new connection is
<a class='link' href='#Directory'>Directory</a>, the rules from the <code>MAXIMIZE</code> case applies.</li>
<li>Otherwise, the rights will be <a class='link' href='#RightsRequest.at_least'>RightsRequest.at_least</a> if it
does not exceed rights on the current connection.</li>
<li>Otherwise, <code>object_request</code> should be closed with
<code>ZX_ERR_ACCESS_DENIED</code>.</li>
</ul>
<p>The motivation for this enum is to facilitate implementing POSIX
compatibility layers. The POSIX file permission model relies on ambient
authority: access control on files are resolved based on the <code>mode</code> of
the file, and the current user. There is no concept of hierarchical
permissions. Fuchsia, on the other hand, restricts rights on file
connections to never exceed that of its containing directory connection.</p>

</td>
        </tr></table>

### SeekOrigin [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SeekOrigin}
Type: <code>uint32</code>

*Defined in [fuchsia.io/file2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=188)*

<p>The reference point for updating the seek offset. See <a class='link' href='#File.Seek'>File.Seek</a>.</p>
<p>This enum matches the <code>zx_stream_seek_origin_t</code> enum.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SeekOrigin.START">
            <td><h3 id="SeekOrigin.START" class="add-link hide-from-toc">START</h3></td>
            <td><code>0</code></td>
            <td><p>Seek from the start of the file.
The seek offset will be set to <code>offset</code> bytes.
The seek offset cannot be negative in this case.</p>

</td>
        </tr><tr id="SeekOrigin.CURRENT">
            <td><h3 id="SeekOrigin.CURRENT" class="add-link hide-from-toc">CURRENT</h3></td>
            <td><code>1</code></td>
            <td><p>Seek from the current position in the file.
The seek offset will be the current seek offset plus <code>offset</code> bytes.</p>

</td>
        </tr><tr id="SeekOrigin.END">
            <td><h3 id="SeekOrigin.END" class="add-link hide-from-toc">END</h3></td>
            <td><code>2</code></td>
            <td><p>Seek from the end of the file.
The seek offset will be the file size plus <code>offset</code> bytes.</p>

</td>
        </tr></table>



## **TABLES**

### AdvisoryLockRequest  {#AdvisoryLockRequest data-text="AdvisoryLockRequest"}


*Defined in [fuchsia.io/locking.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/locking.fidl;l=90)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="AdvisoryLockRequest.type">
            <td><h3 id="AdvisoryLockRequest.type" class="add-link hide-from-toc">1</h3></td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#AdvisoryLockType'>AdvisoryLockType</a></code>
            </td>
            <td><p>The type of lock to be acquired.</p>
<p>If this field is absent, the <a class='link' href='#AdvisoryLock'>AdvisoryLock</a> method will fail
with ZX_ERR_INVALID_ARGS.</p>

</td>
        </tr><tr id="AdvisoryLockRequest.range">
            <td><h3 id="AdvisoryLockRequest.range" class="add-link hide-from-toc">2</h3></td>
            <td><code>range</code></td>
            <td>
                <code><a class='link' href='#AdvisoryLockRange'>AdvisoryLockRange</a></code>
            </td>
            <td><p>The byte range within the file to be locked. See <a class='link' href='#AdvisoryLockRange'>AdvisoryLockRange</a>
for semantics.</p>
<p>If this field is absent, the range defaults to the entire file.</p>

</td>
        </tr><tr id="AdvisoryLockRequest.wait">
            <td><h3 id="AdvisoryLockRequest.wait" class="add-link hide-from-toc">3</h3></td>
            <td><code>wait</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the file should wait reply to the <a class='link' href='#AdvisoryLock'>AdvisoryLock</a>
method until the requested lock can be acquired.</p>
<p>If this field is absent, the file will not wait.</p>

</td>
        </tr></table>

### ConnectionInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ConnectionInfo data-text="ConnectionInfo"}


*Defined in [fuchsia.io/connection-info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/connection-info.fidl;l=8)*

<p>Returns run-time information about a node that is specific to the
current connection.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ConnectionInfo.representation">
            <td><h3 id="ConnectionInfo.representation" class="add-link hide-from-toc">1</h3></td>
            <td><code>representation</code></td>
            <td>
                <code><a class='link' href='#Representation'>Representation</a></code>
            </td>
            <td><p>The active variant corresponds to one of the supported protocols
of the node, and represents the result of the connection-time
negotiation. Provides auxiliary handles if applicable.</p>

</td>
        </tr><tr id="ConnectionInfo.rights">
            <td><h3 id="ConnectionInfo.rights" class="add-link hide-from-toc">2</h3></td>
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='#Rights'>Rights</a></code>
            </td>
            <td><p>Information about the rights possessed by the current connection.
Note: <code>rights</code> limits the set of operations allowed on the connection,
but does not guarantee their availability. For example, one may have
the <a class='link' href='#Rights.EXECUTE'>Rights.EXECUTE</a> right on a file connection, but the file itself
does not have the <code>EXECUTE</code> ability, and hence cannot be executed.
See <a class='link' href='#ConnectionOptions.rights'>ConnectionOptions.rights</a>.</p>

</td>
        </tr><tr id="ConnectionInfo.available_operations">
            <td><h3 id="ConnectionInfo.available_operations" class="add-link hide-from-toc">3</h3></td>
            <td><code>available_operations</code></td>
            <td>
                <code><a class='link' href='#Operations'>Operations</a></code>
            </td>
            <td><p>The set of available operations on this channel. It is always the
intersection between the rights possessed by this connection, and the
abilities of the node. The value may be zero in the case of an empty
intersection.
See <a class='link' href='#ConnectionOptions.rights'>ConnectionOptions.rights</a>.</p>

</td>
        </tr></table>

### ConnectionOptions  {#ConnectionOptions data-text="ConnectionOptions"}


*Defined in [fuchsia.io/connection-options.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/connection-options.fidl;l=7)*

<p>Options for <a class='link' href='#Directory.Open'>Directory.Open</a> and <a class='link' href='#Node.Reopen'>Node.Reopen</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ConnectionOptions.flags">
            <td><h3 id="ConnectionOptions.flags" class="add-link hide-from-toc">1</h3></td>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#ConnectionFlags'>ConnectionFlags</a></code>
            </td>
            <td><p>Flags which can affect the behavior when opening and reopening.
If absent, assumes a default of zero.</p>

</td>
        </tr><tr id="ConnectionOptions.protocols">
            <td><h3 id="ConnectionOptions.protocols" class="add-link hide-from-toc">2</h3></td>
            <td><code>protocols</code></td>
            <td>
                <code><a class='link' href='#NodeProtocols'>NodeProtocols</a></code>
            </td>
            <td><p>Specifies the set of representations accepted by the client, to support
a form of protocol negotiation on the node being opened.
Refer to the definition of <a class='link' href='#NodeProtocols'>NodeProtocols</a> for more details.
It cannot be zero.</p>
<p>In addition, clients may assert the type of the object by setting
the protocol corresponding to the expected type:</p>
<ul>
<li>If the caller expected a directory but the node cannot be accessed
as a directory, the error is <code>ZX_ERR_NOT_DIR</code>.</li>
<li>If the caller expected a file but the node cannot be accessed as a
file, the error is <code>ZX_ERR_NOT_FILE</code>.</li>
<li>In other mismatched cases, the error is <code>ZX_ERR_WRONG_TYPE</code>.</li>
</ul>
<p>During <a class='link' href='#Directory.Open'>Directory.Open</a>, if a new object is to be created, <code>protocols</code>
determines the type of object to create; it must be present.
If a valid object type cannot be unambiguously inferred e.g.
both <code>DIRECTORY</code> and <code>FILE</code> were set, the request must fail.</p>
<p>During <a class='link' href='#Node.Reopen'>Node.Reopen</a>, clients may specify a different but compatible
<code>protocols</code> to do a &quot;protocol upgrade&quot;.</p>
<p>If more than one protocol is present in <code>protocols</code>, the resultant
protocol may become any one of them. Clients should specify
<a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a> to receive a
<a class='link' href='#Node.OnConnectionInfo'>Node.OnConnectionInfo</a> event, in order to ascertain the protocol.</p>
<p>If absent, indicates that the caller accepts any type of node, and
the resulting protocol is unspecified.</p>

</td>
        </tr><tr id="ConnectionOptions.rights_request">
            <td><h3 id="ConnectionOptions.rights_request" class="add-link hide-from-toc">3</h3></td>
            <td><code>rights_request</code></td>
            <td>
                <code><a class='link' href='#RightsRequest'>RightsRequest</a></code>
            </td>
            <td><p>Requests rights on the new connection according to the specified rules.
See <a class='link' href='#RightsRequest'>RightsRequest</a>.</p>
<h2>Rights Hierarchy</h2>
<p>Respecting principles of least privileges, rights in general must meet
the following restrictions:</p>
<ul>
<li>A connection must have nonzero rights.</li>
<li>From the perspective of a client, rights must never increase in a
derived connection.</li>
<li>From the perspective of a directory proxy, it must ensure that
new connections opened through it cannot have more rights than
the connection where the proxy received the <code>Open</code>/<code>Reopen</code> call.</li>
</ul>
<p>The proper enforcement of the rights hierarchy is a powerful refinement
over the existing access control facilities offered by directory
sandboxing.</p>
<h2>Rights Inheritance</h2>
<p>If <code>rights_request</code> is absent, inherits at most the rights on the source
connection:</p>
<ul>
<li>During <a class='link' href='#Node.Reopen'>Node.Reopen</a>, the new connection would have the same rights
as the connection where the <code>Reopen</code> call is made.</li>
<li>During <a class='link' href='#Directory.Open'>Directory.Open</a>, the rights on the connection would inherit
from the connection where the <code>Open</code> call is made. If the path crosses
intermediate proxies, a proxy may strip elements from the resulting
rights if the intermediate connection does not have the corresponding
rights.</li>
</ul>
<h2>Rights vs Abilities</h2>
<p>The rights on a connection limits the set of operations allowed on that
connection, but does not guarantee their availability, because the
object may not support it. For convenience, clients may query the
<a class='link' href='#ConnectionInfo.available_operations'>ConnectionInfo.available_operations</a> field on a new connection,
which is the intersection of the rights and abilities and indicates the
guaranteed set of available operations.</p>
<p>See <a class='link' href='#Rights'>Rights</a> and <a class='link' href='#Abilities'>Abilities</a>.</p>
<h2>Implementation Notes</h2>
<p>When a directory proxy encounters an absent <code>rights</code> field, let <code>r</code> be
the rights on the connection where it received this request, the proxy
should fill in this field with the following:</p>
<pre><code>RightsRequest {
    at_most: r,
    at_least: 0,
    resolution: RightsResolution.MAXIMIZE,
}
</code></pre>
<p>before forwarding the request to the remote party.</p>

</td>
        </tr></table>

### ConnectorInfo  {#ConnectorInfo data-text="ConnectorInfo"}


*Defined in [fuchsia.io/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/connector.fidl;l=11)*

<p>Auxiliary data for the connector representation of a node, used for
protocol discovery and connection.</p>
<p>It supports connecting to arbitrary protocols exported by the filesystem
server at a path, including ones that do not compose <a class='link' href='#Node2'>Node2</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    </table>

### DatagramSocketInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DatagramSocketInfo data-text="DatagramSocketInfo"}


*Defined in [fuchsia.io/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/socket.fidl;l=9)*

<p>The connection composes <a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#DatagramSocket'>DatagramSocket</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="DatagramSocketInfo.event">
            <td><h3 id="DatagramSocketInfo.event" class="add-link hide-from-toc">1</h3></td>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td>
</td>
        </tr></table>

### DeviceInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DeviceInfo data-text="DeviceInfo"}


*Defined in [fuchsia.io/deprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/deprecated.fidl;l=54)*

<p>The object may be cast to the shared interface of devices.</p>
<p><b>DEPRECATED </b>- devices will be services in the future</p>


<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="DeviceInfo.unused">
            <td><h3 id="DeviceInfo.unused" class="add-link hide-from-toc">1</h3></td>
            <td><code>unused</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>An optional event which transmits information about a device's state.</p>
<p>The <a class='link' href='#DeviceSignal'>DeviceSignal</a> values may be observed on this event.</p>

</td>
        </tr></table>

### DirectoryEntry  {#DirectoryEntry data-text="DirectoryEntry"}


*Defined in [fuchsia.io/directory-entry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory-entry.fidl;l=10)*

<p>Information about an immediate child node of a directory.</p>
<p>If a particular attribute is not applicable or not supported,
implementations should leave the corresponding field absent.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="DirectoryEntry.name">
            <td><h3 id="DirectoryEntry.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#Name'>Name</a></code>
            </td>
            <td><p>Name of the node. This field must be present.</p>

</td>
        </tr><tr id="DirectoryEntry.protocols">
            <td><h3 id="DirectoryEntry.protocols" class="add-link hide-from-toc">2</h3></td>
            <td><code>protocols</code></td>
            <td>
                <code><a class='link' href='#NodeProtocols'>NodeProtocols</a></code>
            </td>
            <td><p>Describes the kinds of representations supported by the node.</p>

</td>
        </tr><tr id="DirectoryEntry.abilities">
            <td><h3 id="DirectoryEntry.abilities" class="add-link hide-from-toc">3</h3></td>
            <td><code>abilities</code></td>
            <td>
                <code><a class='link' href='#Abilities'>Abilities</a></code>
            </td>
            <td><p>Describes the kinds of operations supported by the node.</p>

</td>
        </tr><tr id="DirectoryEntry.id">
            <td><h3 id="DirectoryEntry.id" class="add-link hide-from-toc">4</h3></td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td><p>An ID for the node. See <a class='link' href='#Id'>Id</a>.
This <code>id</code> should be unique among all entries of a directory.</p>

</td>
        </tr></table>

### DirectoryEnumerateOptions  {#DirectoryEnumerateOptions data-text="DirectoryEnumerateOptions"}


*Defined in [fuchsia.io/directory-iterator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory-iterator.fidl;l=33)*

<p>Options to pass to <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory.Enumerate'>Directory.Enumerate</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    </table>

### DirectoryInfo  {#DirectoryInfo data-text="DirectoryInfo"}


*Defined in [fuchsia.io/directory2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory2.fidl;l=203)*

<p>Auxiliary data for the directory representation of a node.
The selection of this variant in <a class='link' href='#Representation'>Representation</a> implies that the
connection speaks the <a class='link' href='#Directory'>Directory</a> protocol.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    </table>

### DirectoryWatchOptions  {#DirectoryWatchOptions data-text="DirectoryWatchOptions"}


*Defined in [fuchsia.io/directory-watcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory-watcher.fidl;l=32)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    </table>

### FileInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#FileInfo data-text="FileInfo"}


*Defined in [fuchsia.io/file2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=228)*

<p>Auxiliary data for the file representation of a node.
The selection of this variant in <a class='link' href='#Representation'>Representation</a> implies that the
connection speaks the <a class='link' href='#File'>File</a> protocol.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="FileInfo.observer">
            <td><h3 id="FileInfo.observer" class="add-link hide-from-toc">1</h3></td>
            <td><code>observer</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td><p>An optional event which transmits information about an object's
readability or writability. This event relays information about the
underlying object, not the capability granted to client: this event
may be signalled &quot;readable&quot; on a connection that does not have
the capability to read.</p>
<p>This event will be present if the following conditions are met:</p>
<ul>
<li>The <code>available_operations</code> on the file connection is not empty.</li>
<li>The filesystem supports signalling readability/writability events.</li>
</ul>
<p>The <a class='link' href='#FileSignal'>FileSignal</a> values may be observed on this event.</p>

</td>
        </tr><tr id="FileInfo.is_append">
            <td><h3 id="FileInfo.is_append" class="add-link hide-from-toc">2</h3></td>
            <td><code>is_append</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Returns if the file is opened in append mode.
In append mode, the seek offset is moved to the end before every
write, the two steps performed in an atomic manner.</p>

</td>
        </tr><tr id="FileInfo.stream">
            <td><h3 id="FileInfo.stream" class="add-link hide-from-toc">3</h3></td>
            <td><code>stream</code></td>
            <td>
                <code>handle&lt;stream&gt;</code>
            </td>
            <td><p>An optional stream object, which can be used to read to and write from
the file.</p>
<p>Reading and writing the file using the stream object can be up to 20x
faster than reading and writing the file using the Read and Write
operations in the <a class='link' href='#File'>File</a> protocol.</p>

</td>
        </tr></table>

### MemoryInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#MemoryInfo data-text="MemoryInfo"}


*Defined in [fuchsia.io/memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/memory.fidl;l=20)*

<p>Auxiliary data for the memory object representation of a node.
The node is a file which is represented as a VMO.
The selection of this variant in <a class='link' href='#Representation'>Representation</a> implies that the
connection speaks the <a class='link' href='#Memory'>Memory</a> protocol.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="MemoryInfo.buffer">
            <td><h3 id="MemoryInfo.buffer" class="add-link hide-from-toc">1</h3></td>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Range'>Range</a></code>
            </td>
            <td><p>Although a VMO is returned as a part of this structure, that VMO may
back multiple files. To identify the logical portion of the VMO that
represents the single file, offset and size are also supplied.</p>
<p>If the range covers the entire VMO (i.e. the offset is zero and the
length matches the size of the VMO), then all clients must receive a
VMO with the same koid. This can be a duplicate of the same underlying
page-aligned VMO.</p>
<p>The rights on this VMO should correspond to the rights on the
node connection.</p>

</td>
        </tr></table>

### NodeAttributes2  {#NodeAttributes2 data-text="NodeAttributes2"}


*Defined in [fuchsia.io/node-attributes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node-attributes.fidl;l=14)*

<p>Objective information about a filesystem node.
See <a class='link' href='#Node.GetAttributes'>Node.GetAttributes</a> and <a class='link' href='#Node.UpdateAttributes'>Node.UpdateAttributes</a>.</p>
<p>The attributes of a node should be stable, independent of the
specific protocol used to access it.</p>
<p>If a particular attribute is not applicable or not supported,
filesystems should leave the corresponding field absent.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="NodeAttributes2.protocols">
            <td><h3 id="NodeAttributes2.protocols" class="add-link hide-from-toc">1</h3></td>
            <td><code>protocols</code></td>
            <td>
                <code><a class='link' href='#NodeProtocols'>NodeProtocols</a></code>
            </td>
            <td><p>Describes the kinds of representations supported by the node.
Note: This is not the result of the connection-time negotiation,
which is conveyed via <code>representation</code>.</p>
<p>This attribute is read-only.</p>

</td>
        </tr><tr id="NodeAttributes2.abilities">
            <td><h3 id="NodeAttributes2.abilities" class="add-link hide-from-toc">2</h3></td>
            <td><code>abilities</code></td>
            <td>
                <code><a class='link' href='#Abilities'>Abilities</a></code>
            </td>
            <td><p>Describes the kinds of operations supported by the node.
Note: This is distinct from the rights used at connection time.</p>
<p>This attribute is read-only.</p>

</td>
        </tr><tr id="NodeAttributes2.content_size">
            <td><h3 id="NodeAttributes2.content_size" class="add-link hide-from-toc">3</h3></td>
            <td><code>content_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Node size, in bytes.</p>
<p>This attribute is read-only.</p>

</td>
        </tr><tr id="NodeAttributes2.storage_size">
            <td><h3 id="NodeAttributes2.storage_size" class="add-link hide-from-toc">4</h3></td>
            <td><code>storage_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Space needed to store the node (possibly larger than size), in bytes.</p>
<p>This attribute is read-only.</p>

</td>
        </tr><tr id="NodeAttributes2.link_count">
            <td><h3 id="NodeAttributes2.link_count" class="add-link hide-from-toc">5</h3></td>
            <td><code>link_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of hard links to the node. It must be at least one.</p>
<p>This attribute is read-only.</p>

</td>
        </tr><tr id="NodeAttributes2.creation_time">
            <td><h3 id="NodeAttributes2.creation_time" class="add-link hide-from-toc">6</h3></td>
            <td><code>creation_time</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Time of creation in nanoseconds since the Unix epoch, UTC.
It may be updated manually after creation.</p>

</td>
        </tr><tr id="NodeAttributes2.modification_time">
            <td><h3 id="NodeAttributes2.modification_time" class="add-link hide-from-toc">7</h3></td>
            <td><code>modification_time</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Time of last modification in nanoseconds since the Unix epoch, UTC.</p>

</td>
        </tr><tr id="NodeAttributes2.id">
            <td><h3 id="NodeAttributes2.id" class="add-link hide-from-toc">8</h3></td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td><p>An ID for the node. See <a class='link' href='#Id'>Id</a>.
This <code>id</code> should be unique among all entries of a directory.</p>
<p>This attribute is read-only.</p>

</td>
        </tr></table>

### PipeInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PipeInfo data-text="PipeInfo"}


*Defined in [fuchsia.io/pipe.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/pipe.fidl;l=21)*

<p>The pipe representation of a node.
A pipe is a data streaming interface, commonly used for standard in/out.
There is no universal requirement as to if it is uni- or bi-directional.
The selection of this variant in <a class='link' href='#Representation'>Representation</a> implies that the
connection speaks the <a class='link' href='#Pipe'>Pipe</a> protocol.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="PipeInfo.socket">
            <td><h3 id="PipeInfo.socket" class="add-link hide-from-toc">1</h3></td>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>The backing socket transport for the pipe.
The rights on this socket should correspond to the rights on the
node connection.</p>

</td>
        </tr></table>

### RawSocketInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RawSocketInfo data-text="RawSocketInfo"}


*Defined in [fuchsia.io/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/socket.fidl;l=19)*

<p>The connection composes <a class='link' href='../fuchsia.posix.socket.raw/'>fuchsia.posix.socket.raw</a>/<a class='link' href='../fuchsia.posix.socket.raw/#Socket'>Socket</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="RawSocketInfo.event">
            <td><h3 id="RawSocketInfo.event" class="add-link hide-from-toc">1</h3></td>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocketInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#StreamSocketInfo data-text="StreamSocketInfo"}


*Defined in [fuchsia.io/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/socket.fidl;l=14)*

<p>The connection composes <a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#StreamSocket'>StreamSocket</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="StreamSocketInfo.socket">
            <td><h3 id="StreamSocketInfo.socket" class="add-link hide-from-toc">1</h3></td>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td>
</td>
        </tr></table>

### TtyInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#TtyInfo data-text="TtyInfo"}


*Defined in [fuchsia.io/deprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/deprecated.fidl;l=63)*

<p>The object may be cast to a Tty interface.</p>
<p><b>DEPRECATED </b>- tty functionalities may be covered by a tty service</p>


<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="TtyInfo.event">
            <td><h3 id="TtyInfo.event" class="add-link hide-from-toc">1</h3></td>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>An optional event which transmits information about a device's state.</p>
<p>The <a class='link' href='#DeviceSignal'>DeviceSignal</a> values may be observed on this event.</p>

</td>
        </tr></table>

### UnlinkOptions  {#UnlinkOptions data-text="UnlinkOptions"}


*Defined in [fuchsia.io/directory2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory2.fidl;l=206)*

<p>Options for <a class='link' href='#Directory.Unlink'>Directory.Unlink</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="UnlinkOptions.flags">
            <td><h3 id="UnlinkOptions.flags" class="add-link hide-from-toc">1</h3></td>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#UnlinkFlags'>UnlinkFlags</a></code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### AdvisoryLocking_AdvisoryLock_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#AdvisoryLocking_AdvisoryLock_Result data-text="AdvisoryLocking_AdvisoryLock_Result"}
*Defined in [fuchsia.io/locking.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/locking.fidl;l=48)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="AdvisoryLocking_AdvisoryLock_Result.response">
            <td><h3 id="AdvisoryLocking_AdvisoryLock_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AdvisoryLocking_AdvisoryLock_Response'>AdvisoryLocking_AdvisoryLock_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AdvisoryLocking_AdvisoryLock_Result.err">
            <td><h3 id="AdvisoryLocking_AdvisoryLock_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Directory2_Link2_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Directory2_Link2_Result data-text="Directory2_Link2_Result"}
*Defined in [fuchsia.io/directory2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory2.fidl;l=161)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Directory2_Link2_Result.response">
            <td><h3 id="Directory2_Link2_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Directory2_Link2_Response'>Directory2_Link2_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Directory2_Link2_Result.err">
            <td><h3 id="Directory2_Link2_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Directory2_Rename_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Directory2_Rename_Result data-text="Directory2_Rename_Result"}
*Defined in [fuchsia.io/directory2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory2.fidl;l=137)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Directory2_Rename_Result.response">
            <td><h3 id="Directory2_Rename_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Directory2_Rename_Response'>Directory2_Rename_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Directory2_Rename_Result.err">
            <td><h3 id="Directory2_Rename_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Directory2_Unlink_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Directory2_Unlink_Result data-text="Directory2_Unlink_Result"}
*Defined in [fuchsia.io/directory2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory2.fidl;l=105)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Directory2_Unlink_Result.response">
            <td><h3 id="Directory2_Unlink_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Directory2_Unlink_Response'>Directory2_Unlink_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Directory2_Unlink_Result.err">
            <td><h3 id="Directory2_Unlink_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DirectoryIterator_GetNext_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DirectoryIterator_GetNext_Result data-text="DirectoryIterator_GetNext_Result"}
*Defined in [fuchsia.io/directory-iterator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory-iterator.fidl;l=23)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="DirectoryIterator_GetNext_Result.response">
            <td><h3 id="DirectoryIterator_GetNext_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DirectoryIterator_GetNext_Response'>DirectoryIterator_GetNext_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DirectoryIterator_GetNext_Result.err">
            <td><h3 id="DirectoryIterator_GetNext_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DirectoryWatchedEvent [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DirectoryWatchedEvent data-text="DirectoryWatchedEvent"}
*Defined in [fuchsia.io/directory-watcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory-watcher.fidl;l=35)*

<p>Events returned from <a class='link' href='#DirectoryWatcher.GetNext'>DirectoryWatcher.GetNext</a>.</p>


<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="DirectoryWatchedEvent.existing">
            <td><h3 id="DirectoryWatchedEvent.existing" class="add-link hide-from-toc">1</h3></td>
            <td><code>existing</code></td>
            <td>
                <code><a class='link' href='#DirectoryEntry'>DirectoryEntry</a></code>
            </td>
            <td><p>Indicates a node already existed in the directory when watching started.</p>

</td>
        </tr><tr id="DirectoryWatchedEvent.idle">
            <td><h3 id="DirectoryWatchedEvent.idle" class="add-link hide-from-toc">2</h3></td>
            <td><code>idle</code></td>
            <td>
                <code><a class='link' href='#IdleEvent'>IdleEvent</a></code>
            </td>
            <td><p>Indicates that no more <code>existing</code> events will be sent.</p>

</td>
        </tr><tr id="DirectoryWatchedEvent.added">
            <td><h3 id="DirectoryWatchedEvent.added" class="add-link hide-from-toc">3</h3></td>
            <td><code>added</code></td>
            <td>
                <code><a class='link' href='#DirectoryEntry'>DirectoryEntry</a></code>
            </td>
            <td><p>Indicates a node has been created (either new or moved) into a
directory.</p>

</td>
        </tr><tr id="DirectoryWatchedEvent.removed">
            <td><h3 id="DirectoryWatchedEvent.removed" class="add-link hide-from-toc">4</h3></td>
            <td><code>removed</code></td>
            <td>
                <code><a class='link' href='#Name'>Name</a></code>
            </td>
            <td><p>Indicates a node has been removed (either deleted or moved) from the
directory.</p>

</td>
        </tr></table>

### File2_GetBackingMemory_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#File2_GetBackingMemory_Result data-text="File2_GetBackingMemory_Result"}
*Defined in [fuchsia.io/file2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=180)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="File2_GetBackingMemory_Result.response">
            <td><h3 id="File2_GetBackingMemory_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#File2_GetBackingMemory_Response'>File2_GetBackingMemory_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="File2_GetBackingMemory_Result.err">
            <td><h3 id="File2_GetBackingMemory_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### File2_Read2_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#File2_Read2_Result data-text="File2_Read2_Result"}
*Defined in [fuchsia.io/file2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=63)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="File2_Read2_Result.response">
            <td><h3 id="File2_Read2_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#File2_Read2_Response'>File2_Read2_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="File2_Read2_Result.err">
            <td><h3 id="File2_Read2_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### File2_ReadAt2_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#File2_ReadAt2_Result data-text="File2_ReadAt2_Result"}
*Defined in [fuchsia.io/file2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=118)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="File2_ReadAt2_Result.response">
            <td><h3 id="File2_ReadAt2_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#File2_ReadAt2_Response'>File2_ReadAt2_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="File2_ReadAt2_Result.err">
            <td><h3 id="File2_ReadAt2_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### File2_Resize_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#File2_Resize_Result data-text="File2_Resize_Result"}
*Defined in [fuchsia.io/file2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=162)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="File2_Resize_Result.response">
            <td><h3 id="File2_Resize_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#File2_Resize_Response'>File2_Resize_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="File2_Resize_Result.err">
            <td><h3 id="File2_Resize_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### File2_Seek2_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#File2_Seek2_Result data-text="File2_Seek2_Result"}
*Defined in [fuchsia.io/file2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=37)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="File2_Seek2_Result.response">
            <td><h3 id="File2_Seek2_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#File2_Seek2_Response'>File2_Seek2_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="File2_Seek2_Result.err">
            <td><h3 id="File2_Seek2_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### File2_Write2_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#File2_Write2_Result data-text="File2_Write2_Result"}
*Defined in [fuchsia.io/file2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=92)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="File2_Write2_Result.response">
            <td><h3 id="File2_Write2_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#File2_Write2_Response'>File2_Write2_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="File2_Write2_Result.err">
            <td><h3 id="File2_Write2_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### File2_WriteAt2_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#File2_WriteAt2_Result data-text="File2_WriteAt2_Result"}
*Defined in [fuchsia.io/file2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=146)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="File2_WriteAt2_Result.response">
            <td><h3 id="File2_WriteAt2_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#File2_WriteAt2_Response'>File2_WriteAt2_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="File2_WriteAt2_Result.err">
            <td><h3 id="File2_WriteAt2_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Node2_Close2_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Node2_Close2_Result data-text="Node2_Close2_Result"}
*Defined in [fuchsia.io/node2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node2.fidl;l=40)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Node2_Close2_Result.response">
            <td><h3 id="Node2_Close2_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Node2_Close2_Response'>Node2_Close2_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Node2_Close2_Result.err">
            <td><h3 id="Node2_Close2_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Node2_GetAttributes_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Node2_GetAttributes_Result data-text="Node2_GetAttributes_Result"}
*Defined in [fuchsia.io/node2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node2.fidl;l=103)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Node2_GetAttributes_Result.response">
            <td><h3 id="Node2_GetAttributes_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Node2_GetAttributes_Response'>Node2_GetAttributes_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Node2_GetAttributes_Result.err">
            <td><h3 id="Node2_GetAttributes_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Node2_GetToken2_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Node2_GetToken2_Result data-text="Node2_GetToken2_Result"}
*Defined in [fuchsia.io/node2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node2.fidl;l=85)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Node2_GetToken2_Result.response">
            <td><h3 id="Node2_GetToken2_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Node2_GetToken2_Response'>Node2_GetToken2_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Node2_GetToken2_Result.err">
            <td><h3 id="Node2_GetToken2_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Node2_Sync2_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Node2_Sync2_Result data-text="Node2_Sync2_Result"}
*Defined in [fuchsia.io/node2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node2.fidl;l=130)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Node2_Sync2_Result.response">
            <td><h3 id="Node2_Sync2_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Node2_Sync2_Response'>Node2_Sync2_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Node2_Sync2_Result.err">
            <td><h3 id="Node2_Sync2_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Node2_UpdateAttributes_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Node2_UpdateAttributes_Result data-text="Node2_UpdateAttributes_Result"}
*Defined in [fuchsia.io/node2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node2.fidl;l=117)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Node2_UpdateAttributes_Result.response">
            <td><h3 id="Node2_UpdateAttributes_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Node2_UpdateAttributes_Response'>Node2_UpdateAttributes_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Node2_UpdateAttributes_Result.err">
            <td><h3 id="Node2_UpdateAttributes_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### NodeInfo [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NodeInfo data-text="NodeInfo"}
*Defined in [fuchsia.io/node.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node.fidl;l=12)*

<p>Connection information.</p>
<p>Refer to <a class='link' href='#Node.Describe'>Node.Describe</a> and <a class='link' href='#Node.OnOpen'>Node.OnOpen</a> for usage.</p>


<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="NodeInfo.service">
            <td><h3 id="NodeInfo.service" class="add-link hide-from-toc">1</h3></td>
            <td><code>service</code></td>
            <td>
                <code><a class='link' href='#Service'>Service</a></code>
            </td>
            <td><p>No protocol information was supplied by the connection.</p>

</td>
        </tr><tr id="NodeInfo.file">
            <td><h3 id="NodeInfo.file" class="add-link hide-from-toc">2</h3></td>
            <td><code>file</code></td>
            <td>
                <code><a class='link' href='#FileObject'>FileObject</a></code>
            </td>
            <td><p>The connection composes <a class='link' href='#File'>File</a>.</p>

</td>
        </tr><tr id="NodeInfo.directory">
            <td><h3 id="NodeInfo.directory" class="add-link hide-from-toc">3</h3></td>
            <td><code>directory</code></td>
            <td>
                <code><a class='link' href='#DirectoryObject'>DirectoryObject</a></code>
            </td>
            <td><p>The connection composes <a class='link' href='#Directory'>Directory</a>.</p>

</td>
        </tr><tr id="NodeInfo.pipe">
            <td><h3 id="NodeInfo.pipe" class="add-link hide-from-toc">4</h3></td>
            <td><code>pipe</code></td>
            <td>
                <code><a class='link' href='#PipeObject'>PipeObject</a></code>
            </td>
            <td><p>The connection composes <a class='link' href='#Pipe'>Pipe</a>.</p>

</td>
        </tr><tr id="NodeInfo.vmofile">
            <td><h3 id="NodeInfo.vmofile" class="add-link hide-from-toc">5</h3></td>
            <td><code>vmofile</code></td>
            <td>
                <code><a class='link' href='#Vmofile'>Vmofile</a></code>
            </td>
            <td><p>The connection composes <a class='link' href='#File'>File</a>. Its implementation is backed by a VMO.</p>

</td>
        </tr><tr id="NodeInfo.device">
            <td><h3 id="NodeInfo.device" class="add-link hide-from-toc">6</h3></td>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='#Device'>Device</a></code>
            </td>
            <td>
</td>
        </tr><tr id="NodeInfo.tty">
            <td><h3 id="NodeInfo.tty" class="add-link hide-from-toc">7</h3></td>
            <td><code>tty</code></td>
            <td>
                <code><a class='link' href='#Tty'>Tty</a></code>
            </td>
            <td>
</td>
        </tr><tr id="NodeInfo.">
            <td><h3 id="NodeInfo." class="add-link hide-from-toc">8</h3></td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="NodeInfo.datagram_socket">
            <td><h3 id="NodeInfo.datagram_socket" class="add-link hide-from-toc">9</h3></td>
            <td><code>datagram_socket</code></td>
            <td>
                <code><a class='link' href='#DatagramSocket'>DatagramSocket</a></code>
            </td>
            <td><p>The connection composes <a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#DatagramSocket'>DatagramSocket</a>.</p>

</td>
        </tr><tr id="NodeInfo.stream_socket">
            <td><h3 id="NodeInfo.stream_socket" class="add-link hide-from-toc">10</h3></td>
            <td><code>stream_socket</code></td>
            <td>
                <code><a class='link' href='#StreamSocket'>StreamSocket</a></code>
            </td>
            <td><p>The connection composes <a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#StreamSocket'>StreamSocket</a>.</p>

</td>
        </tr><tr id="NodeInfo.raw_socket">
            <td><h3 id="NodeInfo.raw_socket" class="add-link hide-from-toc">11</h3></td>
            <td><code>raw_socket</code></td>
            <td>
                <code><a class='link' href='#RawSocket'>RawSocket</a></code>
            </td>
            <td><p>The connection composes <a class='link' href='../fuchsia.posix.socket.raw/'>fuchsia.posix.socket.raw</a>/<a class='link' href='../fuchsia.posix.socket.raw/#Socket'>Socket</a>.</p>

</td>
        </tr><tr id="NodeInfo.packet_socket">
            <td><h3 id="NodeInfo.packet_socket" class="add-link hide-from-toc">12</h3></td>
            <td><code>packet_socket</code></td>
            <td>
                <code><a class='link' href='#PacketSocket'>PacketSocket</a></code>
            </td>
            <td><p>The connection composes <a class='link' href='../fuchsia.posix.socket.packet/'>fuchsia.posix.socket.packet</a>/<a class='link' href='../fuchsia.posix.socket.packet/#Socket'>Socket</a>.</p>

</td>
        </tr></table>

### Representation [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Representation data-text="Representation"}
*Defined in [fuchsia.io/connection-info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/connection-info.fidl;l=56)*

<p>Describes how the connection should be handled, and provides auxiliary
handles and information for the connection where applicable.
Refer to <a class='link' href='#Node.Describe'>Node.Describe</a> and <a class='link' href='#Node.OnConnectionInfo'>Node.OnConnectionInfo</a>.</p>
<p>If handles are returned which offer alternative ways of access to the node,
the rights on the handles should correspond to the rights on the connection.</p>
<p>If the client specified more than one protocol in <code>protocols</code> during
<a class='link' href='#Directory.Open'>Directory.Open</a> or <a class='link' href='#Node.Reopen'>Node.Reopen</a>, the <a class='link' href='#Representation'>Representation</a> xunion carries
additionally the result of the connection-time negotiation via its tag.</p>
<p>The elements have one-to-one correspondence with the members of
<a class='link' href='#NodeProtocols'>NodeProtocols</a>.</p>


<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Representation.connector">
            <td><h3 id="Representation.connector" class="add-link hide-from-toc">1</h3></td>
            <td><code>connector</code></td>
            <td>
                <code><a class='link' href='#ConnectorInfo'>ConnectorInfo</a></code>
            </td>
            <td><p>See <a class='link' href='#NodeProtocols.CONNECTOR'>NodeProtocols.CONNECTOR</a>.</p>

</td>
        </tr><tr id="Representation.directory">
            <td><h3 id="Representation.directory" class="add-link hide-from-toc">2</h3></td>
            <td><code>directory</code></td>
            <td>
                <code><a class='link' href='#DirectoryInfo'>DirectoryInfo</a></code>
            </td>
            <td><p>See <a class='link' href='#NodeProtocols.DIRECTORY'>NodeProtocols.DIRECTORY</a>.</p>

</td>
        </tr><tr id="Representation.file">
            <td><h3 id="Representation.file" class="add-link hide-from-toc">3</h3></td>
            <td><code>file</code></td>
            <td>
                <code><a class='link' href='#FileInfo'>FileInfo</a></code>
            </td>
            <td><p>See <a class='link' href='#NodeProtocols.FILE'>NodeProtocols.FILE</a>.</p>

</td>
        </tr><tr id="Representation.memory">
            <td><h3 id="Representation.memory" class="add-link hide-from-toc">4</h3></td>
            <td><code>memory</code></td>
            <td>
                <code><a class='link' href='#MemoryInfo'>MemoryInfo</a></code>
            </td>
            <td><p>See <a class='link' href='#NodeProtocols.MEMORY'>NodeProtocols.MEMORY</a>.</p>

</td>
        </tr><tr id="Representation.pipe">
            <td><h3 id="Representation.pipe" class="add-link hide-from-toc">5</h3></td>
            <td><code>pipe</code></td>
            <td>
                <code><a class='link' href='#PipeInfo'>PipeInfo</a></code>
            </td>
            <td><p>See <a class='link' href='#NodeProtocols.PIPE'>NodeProtocols.PIPE</a>.</p>

</td>
        </tr><tr id="Representation.device">
            <td><h3 id="Representation.device" class="add-link hide-from-toc">6</h3></td>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='#DeviceInfo'>DeviceInfo</a></code>
            </td>
            <td><p><b>DEPRECATED </b>- devices will be services in the future</p>
</td>
        </tr><tr id="Representation.tty">
            <td><h3 id="Representation.tty" class="add-link hide-from-toc">7</h3></td>
            <td><code>tty</code></td>
            <td>
                <code><a class='link' href='#TtyInfo'>TtyInfo</a></code>
            </td>
            <td><p><b>DEPRECATED </b>- tty may not be useful</p>
</td>
        </tr><tr id="Representation.datagram_socket">
            <td><h3 id="Representation.datagram_socket" class="add-link hide-from-toc">8</h3></td>
            <td><code>datagram_socket</code></td>
            <td>
                <code><a class='link' href='#DatagramSocketInfo'>DatagramSocketInfo</a></code>
            </td>
            <td><p>See <a class='link' href='#NodeProtocols.DATAGRAM_SOCKET'>NodeProtocols.DATAGRAM_SOCKET</a>.</p>

</td>
        </tr><tr id="Representation.stream_socket">
            <td><h3 id="Representation.stream_socket" class="add-link hide-from-toc">9</h3></td>
            <td><code>stream_socket</code></td>
            <td>
                <code><a class='link' href='#StreamSocketInfo'>StreamSocketInfo</a></code>
            </td>
            <td><p>See <a class='link' href='#NodeProtocols.STREAM_SOCKET'>NodeProtocols.STREAM_SOCKET</a>.</p>

</td>
        </tr><tr id="Representation.raw_socket">
            <td><h3 id="Representation.raw_socket" class="add-link hide-from-toc">10</h3></td>
            <td><code>raw_socket</code></td>
            <td>
                <code><a class='link' href='#RawSocketInfo'>RawSocketInfo</a></code>
            </td>
            <td><p>See <a class='link' href='#NodeProtocols.RAW_SOCKET'>NodeProtocols.RAW_SOCKET</a>.</p>

</td>
        </tr></table>



## **BITS**

### ConnectionFlags [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ConnectionFlags}
Type: <code>uint64</code>

*Defined in [fuchsia.io/connection-options.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/connection-options.fidl;l=199)*

<p>Flags applicable to both <a class='link' href='#Directory.Open'>Directory.Open</a> and <a class='link' href='#Node.Reopen'>Node.Reopen</a>.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ConnectionFlags.GET_CONNECTION_INFO">
            <td><h3 id="ConnectionFlags.GET_CONNECTION_INFO" class="add-link hide-from-toc">GET_CONNECTION_INFO</h3></td>
            <td>1</td>
            <td><p>Requests that an <a class='link' href='#Node.OnConnectionInfo'>Node.OnConnectionInfo</a> event be sent as the first
message on the protocol request. Requests all fields in the
<a class='link' href='#ConnectionInfo'>ConnectionInfo</a> table. Doing so is more efficient than calling
<a class='link' href='#Node.Describe'>Node.Describe</a> later on the connection.</p>

</td>
        </tr><tr id="ConnectionFlags.CONNECT">
            <td><h3 id="ConnectionFlags.CONNECT" class="add-link hide-from-toc">CONNECT</h3></td>
            <td>2</td>
            <td><p>Connects to the exposed protocol if the node is a Connector.
It is an error to use this flag with other types of nodes.</p>
<p>If both <code>GET_CONNECTION_INFO</code> and <code>CONNECT</code> are specified, the channel
will receive exactly one <a class='link' href='#Node.OnConnectionInfo'>Node.OnConnectionInfo</a> event, after which
the protocol switches from <a class='link' href='#Node'>Node</a> to the intended protocol.
Message sent by the client prior to receiving <a class='link' href='#Node.OnConnectionInfo'>Node.OnConnectionInfo</a>
are queued and processed after the protocol switch.</p>
<p><code>CONNECT</code> cannot be supplied together with <code>APPEND</code>.
<code>CONNECT</code> cannot be supplied together with <code>TRUNCATE</code>.</p>
<p>Requires the <a class='link' href='#Rights.CONNECT'>Rights.CONNECT</a> right on the connection.</p>

</td>
        </tr><tr id="ConnectionFlags.APPEND">
            <td><h3 id="ConnectionFlags.APPEND" class="add-link hide-from-toc">APPEND</h3></td>
            <td>4</td>
            <td><p>Opens the node in append mode, i.e. the connection should seek to the
end of the node before every write.</p>
<p>If the node does not support appending, it should result in a
<code>ZX_ERR_NOT_SUPPORTED</code> epitaph.
Currently, only <a class='link' href='#NodeProtocols.FILE'>NodeProtocols.FILE</a> connections
may be configured for appending.</p>

</td>
        </tr><tr id="ConnectionFlags.TRUNCATE">
            <td><h3 id="ConnectionFlags.TRUNCATE" class="add-link hide-from-toc">TRUNCATE</h3></td>
            <td>8</td>
            <td><p>Truncates the object before usage, by setting its length to 0.
Requires the <a class='link' href='#Rights.WRITE_BYTES'>Rights.WRITE_BYTES</a> right on the connection.</p>
<p>If the node does not support truncating, it should result in a
<code>ZX_ERR_NOT_SUPPORTED</code> epitaph.</p>

</td>
        </tr></table>

### ConnectionInfoQuery [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ConnectionInfoQuery}
Type: <code>uint64</code>

*Defined in [fuchsia.io/connection-info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/connection-info.fidl;l=32)*

<p>Set the relevant bit to one to fetch the corresponding field
during <a class='link' href='#Node.Describe'>Node.Describe</a>.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ConnectionInfoQuery.REPRESENTATION">
            <td><h3 id="ConnectionInfoQuery.REPRESENTATION" class="add-link hide-from-toc">REPRESENTATION</h3></td>
            <td>1</td>
            <td><p>Requests <a class='link' href='#ConnectionInfo.representation'>ConnectionInfo.representation</a>.</p>

</td>
        </tr><tr id="ConnectionInfoQuery.RIGHTS">
            <td><h3 id="ConnectionInfoQuery.RIGHTS" class="add-link hide-from-toc">RIGHTS</h3></td>
            <td>2</td>
            <td><p>Requests <a class='link' href='#ConnectionInfo.rights'>ConnectionInfo.rights</a>.</p>

</td>
        </tr><tr id="ConnectionInfoQuery.AVAILABLE_OPERATIONS">
            <td><h3 id="ConnectionInfoQuery.AVAILABLE_OPERATIONS" class="add-link hide-from-toc">AVAILABLE_OPERATIONS</h3></td>
            <td>4</td>
            <td><p>Requests <a class='link' href='#ConnectionInfo.available_operations'>ConnectionInfo.available_operations</a>.</p>

</td>
        </tr></table>

### DeviceSignal2 [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DeviceSignal2}
Type: <code>uint32</code>

*Defined in [fuchsia.io/deprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/deprecated.fidl;l=39)*

<p><b>DEPRECATED </b>- devices will be services in the future</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DeviceSignal2.READABLE">
            <td><h3 id="DeviceSignal2.READABLE" class="add-link hide-from-toc">READABLE</h3></td>
            <td>16777216</td>
            <td><p>Indicates the device is ready for reading.</p>

</td>
        </tr><tr id="DeviceSignal2.OOB">
            <td><h3 id="DeviceSignal2.OOB" class="add-link hide-from-toc">OOB</h3></td>
            <td>33554432</td>
            <td><p>Indicates an out-of-band state transition has occurred.</p>

</td>
        </tr><tr id="DeviceSignal2.WRITABLE">
            <td><h3 id="DeviceSignal2.WRITABLE" class="add-link hide-from-toc">WRITABLE</h3></td>
            <td>67108864</td>
            <td><p>Indicates the device is ready for writing.</p>

</td>
        </tr><tr id="DeviceSignal2.ERROR">
            <td><h3 id="DeviceSignal2.ERROR" class="add-link hide-from-toc">ERROR</h3></td>
            <td>134217728</td>
            <td><p>Indicates the device has encountered an error state.</p>

</td>
        </tr><tr id="DeviceSignal2.HANGUP">
            <td><h3 id="DeviceSignal2.HANGUP" class="add-link hide-from-toc">HANGUP</h3></td>
            <td>268435456</td>
            <td><p>Indicates the device has hung up on the current connection.</p>

</td>
        </tr></table>

### DirectoryWatchMask [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DirectoryWatchMask}
Type: <code>uint64</code>

*Defined in [fuchsia.io/directory-watcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory-watcher.fidl;l=53)*

<p>Used by <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory.Watch'>Directory.Watch</a> to indicate the types of events
interested by a watcher.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DirectoryWatchMask.EXISTING">
            <td><h3 id="DirectoryWatchMask.EXISTING" class="add-link hide-from-toc">EXISTING</h3></td>
            <td>1</td>
            <td><p>Requests transmission of <code>existing</code> events.</p>

</td>
        </tr><tr id="DirectoryWatchMask.IDLE">
            <td><h3 id="DirectoryWatchMask.IDLE" class="add-link hide-from-toc">IDLE</h3></td>
            <td>2</td>
            <td><p>Requests transmission of <code>idle</code> events.</p>

</td>
        </tr><tr id="DirectoryWatchMask.ADDED">
            <td><h3 id="DirectoryWatchMask.ADDED" class="add-link hide-from-toc">ADDED</h3></td>
            <td>4</td>
            <td><p>Requests transmission of <code>added</code> events.</p>

</td>
        </tr><tr id="DirectoryWatchMask.REMOVED">
            <td><h3 id="DirectoryWatchMask.REMOVED" class="add-link hide-from-toc">REMOVED</h3></td>
            <td>8</td>
            <td><p>Requests transmission of <code>removed</code> events.</p>

</td>
        </tr></table>

### FileSignal [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#FileSignal}
Type: <code>uint32</code>

*Defined in [fuchsia.io/file2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=257)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FileSignal.READABLE">
            <td><h3 id="FileSignal.READABLE" class="add-link hide-from-toc">READABLE</h3></td>
            <td>16777216</td>
            <td><p>Indicates the file is ready for reading.</p>

</td>
        </tr><tr id="FileSignal.WRITABLE">
            <td><h3 id="FileSignal.WRITABLE" class="add-link hide-from-toc">WRITABLE</h3></td>
            <td>33554432</td>
            <td><p>Indicates the file is ready for writing.</p>

</td>
        </tr></table>

### InotifyWatchMask [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#InotifyWatchMask}
Type: <code>uint32</code>

*Defined in [fuchsia.io/inotify.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/inotify.fidl;l=17)*

<p>Used by InotifyAddWatch to indicate the server the events to be watched on.
Also used by <a class='link' href='#Node.Inotify'>Node.Inotify</a> to indicate the types of events
that occured on server side, to be notified to clients. See InotifyEvent.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="InotifyWatchMask.ACCESS">
            <td><h3 id="InotifyWatchMask.ACCESS" class="add-link hide-from-toc">ACCESS</h3></td>
            <td>1</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.MODIFY">
            <td><h3 id="InotifyWatchMask.MODIFY" class="add-link hide-from-toc">MODIFY</h3></td>
            <td>2</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.ATTRIB">
            <td><h3 id="InotifyWatchMask.ATTRIB" class="add-link hide-from-toc">ATTRIB</h3></td>
            <td>4</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.CLOSE_WRITE">
            <td><h3 id="InotifyWatchMask.CLOSE_WRITE" class="add-link hide-from-toc">CLOSE_WRITE</h3></td>
            <td>8</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.CLOSE_NOWRITE">
            <td><h3 id="InotifyWatchMask.CLOSE_NOWRITE" class="add-link hide-from-toc">CLOSE_NOWRITE</h3></td>
            <td>16</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.OPEN">
            <td><h3 id="InotifyWatchMask.OPEN" class="add-link hide-from-toc">OPEN</h3></td>
            <td>32</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.MOVED_FROM">
            <td><h3 id="InotifyWatchMask.MOVED_FROM" class="add-link hide-from-toc">MOVED_FROM</h3></td>
            <td>64</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.MOVED_TO">
            <td><h3 id="InotifyWatchMask.MOVED_TO" class="add-link hide-from-toc">MOVED_TO</h3></td>
            <td>128</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.CREATE">
            <td><h3 id="InotifyWatchMask.CREATE" class="add-link hide-from-toc">CREATE</h3></td>
            <td>256</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.DELETE">
            <td><h3 id="InotifyWatchMask.DELETE" class="add-link hide-from-toc">DELETE</h3></td>
            <td>512</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.DELETE_SELF">
            <td><h3 id="InotifyWatchMask.DELETE_SELF" class="add-link hide-from-toc">DELETE_SELF</h3></td>
            <td>1024</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.MOVE_SELF">
            <td><h3 id="InotifyWatchMask.MOVE_SELF" class="add-link hide-from-toc">MOVE_SELF</h3></td>
            <td>2048</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.UNMOUNT">
            <td><h3 id="InotifyWatchMask.UNMOUNT" class="add-link hide-from-toc">UNMOUNT</h3></td>
            <td>8192</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.Q_OVERFLOW">
            <td><h3 id="InotifyWatchMask.Q_OVERFLOW" class="add-link hide-from-toc">Q_OVERFLOW</h3></td>
            <td>16384</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.IGNORED">
            <td><h3 id="InotifyWatchMask.IGNORED" class="add-link hide-from-toc">IGNORED</h3></td>
            <td>32768</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.ONLYDIR">
            <td><h3 id="InotifyWatchMask.ONLYDIR" class="add-link hide-from-toc">ONLYDIR</h3></td>
            <td>16777216</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.DONT_FOLLOW">
            <td><h3 id="InotifyWatchMask.DONT_FOLLOW" class="add-link hide-from-toc">DONT_FOLLOW</h3></td>
            <td>33554432</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.EXCL_UNLINK">
            <td><h3 id="InotifyWatchMask.EXCL_UNLINK" class="add-link hide-from-toc">EXCL_UNLINK</h3></td>
            <td>67108864</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.MASK_CREATE">
            <td><h3 id="InotifyWatchMask.MASK_CREATE" class="add-link hide-from-toc">MASK_CREATE</h3></td>
            <td>268435456</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.MASK_ADD">
            <td><h3 id="InotifyWatchMask.MASK_ADD" class="add-link hide-from-toc">MASK_ADD</h3></td>
            <td>536870912</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.ISDIRECTORY">
            <td><h3 id="InotifyWatchMask.ISDIRECTORY" class="add-link hide-from-toc">ISDIRECTORY</h3></td>
            <td>1073741824</td>
            <td>
</td>
        </tr><tr id="InotifyWatchMask.ONESHOT">
            <td><h3 id="InotifyWatchMask.ONESHOT" class="add-link hide-from-toc">ONESHOT</h3></td>
            <td>2147483648</td>
            <td>
</td>
        </tr></table>

### NodeAttributesQuery [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#NodeAttributesQuery}
Type: <code>uint64</code>

*Defined in [fuchsia.io/node-attributes.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node-attributes.fidl;l=60)*

<p>When calling <a class='link' href='#Node.GetAttributes'>Node.GetAttributes</a>, set the corresponding bit to one
to query that particular attribute.
The elements here correspond one-to-one with <a class='link' href='#NodeAttributes'>NodeAttributes</a>.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="NodeAttributesQuery.PROTOCOLS">
            <td><h3 id="NodeAttributesQuery.PROTOCOLS" class="add-link hide-from-toc">PROTOCOLS</h3></td>
            <td>1</td>
            <td><p>Requests <a class='link' href='#NodeAttributes.protocols'>NodeAttributes.protocols</a>.</p>

</td>
        </tr><tr id="NodeAttributesQuery.ABILITIES">
            <td><h3 id="NodeAttributesQuery.ABILITIES" class="add-link hide-from-toc">ABILITIES</h3></td>
            <td>2</td>
            <td><p>Requests <a class='link' href='#NodeAttributes.abilities'>NodeAttributes.abilities</a>.</p>

</td>
        </tr><tr id="NodeAttributesQuery.CONTENT_SIZE">
            <td><h3 id="NodeAttributesQuery.CONTENT_SIZE" class="add-link hide-from-toc">CONTENT_SIZE</h3></td>
            <td>4</td>
            <td><p>Requests <a class='link' href='#NodeAttributes.content_size'>NodeAttributes.content_size</a>.</p>

</td>
        </tr><tr id="NodeAttributesQuery.STORAGE_SIZE">
            <td><h3 id="NodeAttributesQuery.STORAGE_SIZE" class="add-link hide-from-toc">STORAGE_SIZE</h3></td>
            <td>8</td>
            <td><p>Requests <a class='link' href='#NodeAttributes.storage_size'>NodeAttributes.storage_size</a>.</p>

</td>
        </tr><tr id="NodeAttributesQuery.LINK_COUNT">
            <td><h3 id="NodeAttributesQuery.LINK_COUNT" class="add-link hide-from-toc">LINK_COUNT</h3></td>
            <td>16</td>
            <td><p>Requests <a class='link' href='#NodeAttributes.link_count'>NodeAttributes.link_count</a>.</p>

</td>
        </tr><tr id="NodeAttributesQuery.CREATION_TIME">
            <td><h3 id="NodeAttributesQuery.CREATION_TIME" class="add-link hide-from-toc">CREATION_TIME</h3></td>
            <td>32</td>
            <td><p>Requests <a class='link' href='#NodeAttributes.creation_time'>NodeAttributes.creation_time</a>.</p>

</td>
        </tr><tr id="NodeAttributesQuery.MODIFICATION_TIME">
            <td><h3 id="NodeAttributesQuery.MODIFICATION_TIME" class="add-link hide-from-toc">MODIFICATION_TIME</h3></td>
            <td>64</td>
            <td><p>Requests <a class='link' href='#NodeAttributes.modification_time'>NodeAttributes.modification_time</a>.</p>

</td>
        </tr><tr id="NodeAttributesQuery.ID">
            <td><h3 id="NodeAttributesQuery.ID" class="add-link hide-from-toc">ID</h3></td>
            <td>128</td>
            <td><p>Requests <a class='link' href='#NodeAttributes.id'>NodeAttributes.id</a>.</p>

</td>
        </tr></table>

### NodeProtocols [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#NodeProtocols}
Type: <code>uint64</code>

*Defined in [fuchsia.io/connection-info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/connection-info.fidl;l=104)*

<p>A node may have multiple supported representations when opening, even though
it may have a fixed underlying identity.</p>
<p>Today, a file is accessed via the <a class='link' href='#File'>File</a> protocol, and sends a
<a class='link' href='#Representation.FileInfo'>Representation.FileInfo</a> when opened with <code>GET_CONNECTION_INFO</code>. However,
in the future we might introduce a more sophisticated <code>FileV2</code> protocol, or
a more efficient <code>SuperFastFile</code> backed by a specialized kernel object.
New clients can request the more advanced representations by specifying
the corresponding bits in <a class='link' href='#NodeProtocols'>NodeProtocols</a>, whereas existing clients
would continue to talk to the node via the old representation.</p>
<p><a class='link' href='#NodeProtocols'>NodeProtocols</a> enables forward-compatibility through a form of protocol
negotiation.</p>
<p>The elements have one-to-one correspondence with the members of
<a class='link' href='#Representation'>Representation</a>.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="NodeProtocols.CONNECTOR">
            <td><h3 id="NodeProtocols.CONNECTOR" class="add-link hide-from-toc">CONNECTOR</h3></td>
            <td>1</td>
            <td><p>The connector representation of a node.
The connection will speak either <a class='link' href='#Node'>Node</a>, or some custom
protocol, depending on the flags used during opening and reopening.</p>

</td>
        </tr><tr id="NodeProtocols.DIRECTORY">
            <td><h3 id="NodeProtocols.DIRECTORY" class="add-link hide-from-toc">DIRECTORY</h3></td>
            <td>2</td>
            <td><p>The directory representation of a node.
The connection will speak the <a class='link' href='#Directory'>Directory</a> protocol.</p>

</td>
        </tr><tr id="NodeProtocols.FILE">
            <td><h3 id="NodeProtocols.FILE" class="add-link hide-from-toc">FILE</h3></td>
            <td>4</td>
            <td><p>The file representation of a node.
The connection will speak the <a class='link' href='#File'>File</a> protocol.</p>

</td>
        </tr><tr id="NodeProtocols.MEMORY">
            <td><h3 id="NodeProtocols.MEMORY" class="add-link hide-from-toc">MEMORY</h3></td>
            <td>8</td>
            <td><p>The memory representation of a node. A memory object is a file whose
contents are explicitly backed by some VMO.
The connection will speak the <a class='link' href='#Memory'>Memory</a> protocol, and
<a class='link' href='#Representation'>Representation</a> would contain a <a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Range'>Range</a> object
representing the contents of the file.</p>

</td>
        </tr><tr id="NodeProtocols.PIPE">
            <td><h3 id="NodeProtocols.PIPE" class="add-link hide-from-toc">PIPE</h3></td>
            <td>16</td>
            <td><p>The pipe representation of a node.
The connection will speak the <a class='link' href='#Pipe'>Pipe</a> protocol.</p>

</td>
        </tr><tr id="NodeProtocols.DATAGRAM_SOCKET">
            <td><h3 id="NodeProtocols.DATAGRAM_SOCKET" class="add-link hide-from-toc">DATAGRAM_SOCKET</h3></td>
            <td>32</td>
            <td><p>The datagram socket representation of a node.
The connection will speak the <a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#DatagramSocket'>DatagramSocket</a> protocol.</p>

</td>
        </tr><tr id="NodeProtocols.STREAM_SOCKET">
            <td><h3 id="NodeProtocols.STREAM_SOCKET" class="add-link hide-from-toc">STREAM_SOCKET</h3></td>
            <td>64</td>
            <td><p>The stream socket representation of a node.
The connection will speak the <a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#StreamSocket'>StreamSocket</a> protocol.</p>

</td>
        </tr><tr id="NodeProtocols.RAW_SOCKET">
            <td><h3 id="NodeProtocols.RAW_SOCKET" class="add-link hide-from-toc">RAW_SOCKET</h3></td>
            <td>128</td>
            <td><p>The raw socket representation of a node.
The connection will speak the <a class='link' href='../fuchsia.posix.socket.raw/'>fuchsia.posix.socket.raw</a>/<a class='link' href='../fuchsia.posix.socket.raw/#Socket'>Socket</a> protocol.</p>

</td>
        </tr><tr id="NodeProtocols.DEVICE">
            <td><h3 id="NodeProtocols.DEVICE" class="add-link hide-from-toc">DEVICE</h3></td>
            <td>268435456</td>
            <td><p><b>DEPRECATED </b>- devices will be services in the future</p>
</td>
        </tr><tr id="NodeProtocols.TTY">
            <td><h3 id="NodeProtocols.TTY" class="add-link hide-from-toc">TTY</h3></td>
            <td>536870912</td>
            <td><p><b>DEPRECATED </b>- tty functionalities may be covered by a tty service</p>
</td>
        </tr></table>

### Operations [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Operations}
Type: <code>uint64</code>

*Defined in [fuchsia.io/rights-abilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/rights-abilities.fidl;l=11)*

<p>The common members definition behind <a class='link' href='#Rights'>Rights</a> and <a class='link' href='#Abilities'>Abilities</a>.
Note that Directory operations are distinct from File operations, with the
exception of some common operations (e.g. <code>GET_ATTRIBUTES</code>) defined on the
underlying <a class='link' href='#Node'>Node</a>.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Operations.CONNECT">
            <td><h3 id="Operations.CONNECT" class="add-link hide-from-toc">CONNECT</h3></td>
            <td>1</td>
            <td><p>Connecting to a service.</p>

</td>
        </tr><tr id="Operations.READ_BYTES">
            <td><h3 id="Operations.READ_BYTES" class="add-link hide-from-toc">READ_BYTES</h3></td>
            <td>2</td>
            <td><p>Reading from the byte contents of a node.</p>

</td>
        </tr><tr id="Operations.WRITE_BYTES">
            <td><h3 id="Operations.WRITE_BYTES" class="add-link hide-from-toc">WRITE_BYTES</h3></td>
            <td>4</td>
            <td><p>Writing to the byte contents of a node.</p>

</td>
        </tr><tr id="Operations.EXECUTE">
            <td><h3 id="Operations.EXECUTE" class="add-link hide-from-toc">EXECUTE</h3></td>
            <td>8</td>
            <td><p>Execute the byte contents of a node.</p>

</td>
        </tr><tr id="Operations.GET_ATTRIBUTES">
            <td><h3 id="Operations.GET_ATTRIBUTES" class="add-link hide-from-toc">GET_ATTRIBUTES</h3></td>
            <td>16</td>
            <td><p>Reading the attributes of a node.</p>

</td>
        </tr><tr id="Operations.UPDATE_ATTRIBUTES">
            <td><h3 id="Operations.UPDATE_ATTRIBUTES" class="add-link hide-from-toc">UPDATE_ATTRIBUTES</h3></td>
            <td>32</td>
            <td><p>Updating the attributes of a node.</p>

</td>
        </tr><tr id="Operations.ENUMERATE">
            <td><h3 id="Operations.ENUMERATE" class="add-link hide-from-toc">ENUMERATE</h3></td>
            <td>64</td>
            <td><p>Reading the list of entries in a directory.</p>

</td>
        </tr><tr id="Operations.TRAVERSE">
            <td><h3 id="Operations.TRAVERSE" class="add-link hide-from-toc">TRAVERSE</h3></td>
            <td>128</td>
            <td><p>Opening a node from a directory.</p>
<p>When used in <code>ConnectionOptions.rights</code>, it must be specified together
with <a class='link' href='#Rights.ENUMERATE'>Rights.ENUMERATE</a>, since one can always probe the directory
contents by opening children.</p>

</td>
        </tr><tr id="Operations.MODIFY_DIRECTORY">
            <td><h3 id="Operations.MODIFY_DIRECTORY" class="add-link hide-from-toc">MODIFY_DIRECTORY</h3></td>
            <td>256</td>
            <td><p>Modifying the list of entries in a directory.
For example: node creation, renaming, linking, unlinking, etc.</p>
<p>When used in <code>ConnectionOptions.rights</code>, it must be specified together
with <a class='link' href='#Rights.ENUMERATE'>Rights.ENUMERATE</a>, since one can always probe the directory
contents by triggering name conflicts during node creation.</p>

</td>
        </tr></table>

### UnlinkFlags [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#UnlinkFlags}
Type: <code>uint64</code>

*Defined in [fuchsia.io/directory2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory2.fidl;l=211)*

<p>Flags for <a class='link' href='#Directory.Unlink'>Directory.Unlink</a>.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="UnlinkFlags.MUST_BE_DIRECTORY">
            <td><h3 id="UnlinkFlags.MUST_BE_DIRECTORY" class="add-link hide-from-toc">MUST_BE_DIRECTORY</h3></td>
            <td>1</td>
            <td><p>If set, the unlink will fail (with ZX_ERR_NOT_DIR) if the object is not a directory.</p>

</td>
        </tr></table>

### VmoFlags [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#VmoFlags}
Type: <code>uint64</code>

*Defined in [fuchsia.io/file2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=203)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="VmoFlags.READ">
            <td><h3 id="VmoFlags.READ" class="add-link hide-from-toc">READ</h3></td>
            <td>1</td>
            <td><p>Requests that the VMO be readable.</p>

</td>
        </tr><tr id="VmoFlags.WRITE">
            <td><h3 id="VmoFlags.WRITE" class="add-link hide-from-toc">WRITE</h3></td>
            <td>2</td>
            <td><p>Requests that the VMO be writable.</p>

</td>
        </tr><tr id="VmoFlags.EXECUTE">
            <td><h3 id="VmoFlags.EXECUTE" class="add-link hide-from-toc">EXECUTE</h3></td>
            <td>4</td>
            <td><p>Request that the VMO be executable.</p>

</td>
        </tr><tr id="VmoFlags.PRIVATE_CLONE">
            <td><h3 id="VmoFlags.PRIVATE_CLONE" class="add-link hide-from-toc">PRIVATE_CLONE</h3></td>
            <td>65536</td>
            <td><p>Require a copy-on-write clone of the underlying VMO.
The request should fail if the VMO cannot be cloned.
May not be supplied with <code>SHARED_BUFFER</code>.</p>

</td>
        </tr><tr id="VmoFlags.SHARED_BUFFER">
            <td><h3 id="VmoFlags.SHARED_BUFFER" class="add-link hide-from-toc">SHARED_BUFFER</h3></td>
            <td>131072</td>
            <td><p>Require an exact (non-cloned) handle to the underlying VMO.
All clients using this flag would get a VMO with the same koid.
The request should fail if a handle to the exact VMO cannot be returned.
May not be supplied with <code>PRIVATE_CLONE</code>.</p>

</td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="CLONE_FLAG_SAME_RIGHTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=88">CLONE_FLAG_SAME_RIGHTS</a></td>
            <td>
                    <code>67108864</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>When used during clone, the new connection inherits the rights on the source connection,
regardless if it is a file or directory. Otherwise, clone attempts to use the requested rights.
It is invalid to pass any of the <code>OPEN_RIGHT_*</code> flags together with <code>CLONE_FLAG_SAME_RIGHTS</code>.</p>

</td>
        </tr>
    <tr id="CLOSE_ALL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/inotify.fidl;l=46">CLOSE_ALL</a></td>
            
            <td>
</td>
        </tr>
    <tr id="DEVICE_SIGNAL_ERROR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/deprecated.fidl;l=15">DEVICE_SIGNAL_ERROR</a></td>
            <td>
                    <code>134217728</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Indicates the device has encountered an error state.</p>

</td>
        </tr>
    <tr id="DEVICE_SIGNAL_HANGUP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/deprecated.fidl;l=17">DEVICE_SIGNAL_HANGUP</a></td>
            <td>
                    <code>268435456</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Indicates the device has hung up on the current connection.</p>

</td>
        </tr>
    <tr id="DEVICE_SIGNAL_OOB">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/deprecated.fidl;l=11">DEVICE_SIGNAL_OOB</a></td>
            <td>
                    <code>33554432</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Indicates an out-of-band state transition has occurred.</p>

</td>
        </tr>
    <tr id="DEVICE_SIGNAL_READABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/deprecated.fidl;l=9">DEVICE_SIGNAL_READABLE</a></td>
            <td>
                    <code>16777216</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Indicates the device is ready for reading.</p>

</td>
        </tr>
    <tr id="DEVICE_SIGNAL_WRITABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/deprecated.fidl;l=13">DEVICE_SIGNAL_WRITABLE</a></td>
            <td>
                    <code>67108864</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Indicates the device is ready for writing.</p>

</td>
        </tr>
    <tr id="DIRENT_TYPE_BLOCK_DEVICE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=120">DIRENT_TYPE_BLOCK_DEVICE</a></td>
            <td>
                    <code>6</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>A dirent representing a block device object.</p>

</td>
        </tr>
    <tr id="DIRENT_TYPE_DIRECTORY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=118">DIRENT_TYPE_DIRECTORY</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>A dirent representing a directory object.</p>

</td>
        </tr>
    <tr id="DIRENT_TYPE_FILE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=122">DIRENT_TYPE_FILE</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>A dirent representing a file object.</p>

</td>
        </tr>
    <tr id="DIRENT_TYPE_SERVICE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=126">DIRENT_TYPE_SERVICE</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>A dirent representing a service object.</p>

</td>
        </tr>
    <tr id="DIRENT_TYPE_SOCKET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=124">DIRENT_TYPE_SOCKET</a></td>
            <td>
                    <code>12</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>A dirent representing a socket object.</p>

</td>
        </tr>
    <tr id="DIRENT_TYPE_UNKNOWN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=116">DIRENT_TYPE_UNKNOWN</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>A dirent with an unknown type.</p>

</td>
        </tr>
    <tr id="INO_UNKNOWN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=130">INO_UNKNOWN</a></td>
            <td>
                    <code>18446744073709551615</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Nodes which do not have ino values should return this value
from Readdir and GetAttr.</p>

</td>
        </tr>
    <tr id="MAX_BUF">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file.fidl;l=12">MAX_BUF</a></td>
            <td>
                    <code>8192</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximal buffer size which can be transmitted for buffered operations.
This capacity is currently set somewhat arbitrarily.</p>

</td>
        </tr>
    <tr id="MAX_DIRECTORY_BATCH_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory-iterator.fidl;l=30">MAX_DIRECTORY_BATCH_SIZE</a></td>
            <td>
                    <code>8192</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum number of directory entires or watcher events returned
in a batch by a hanging-get pattern.</p>

</td>
        </tr>
    <tr id="MAX_FILENAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=110">MAX_FILENAME</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum length, in bytes, of a single filesystem component.</p>

</td>
        </tr>
    <tr id="MAX_FS_NAME_BUFFER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node.fidl;l=108">MAX_FS_NAME_BUFFER</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/io.fidl;l=26">MAX_NAME_LENGTH</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum length, in bytes, of a single filesystem component.</p>

</td>
        </tr>
    <tr id="MAX_PATH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=108">MAX_PATH</a></td>
            <td>
                    <code>4096</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum length, in bytes, of a filesystem string.</p>

</td>
        </tr>
    <tr id="MAX_PATH_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/io.fidl;l=47">MAX_PATH_LENGTH</a></td>
            <td>
                    <code>4095</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum length, in bytes, of a filesystem path.</p>

</td>
        </tr>
    <tr id="MAX_TRANSFER_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=12">MAX_TRANSFER_SIZE</a></td>
            <td>
                    <code>8192</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum I/O size that is allowed for read/write operations using
byte vectors.</p>

</td>
        </tr>
    <tr id="MODE_PROTECTION_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=94">MODE_PROTECTION_MASK</a></td>
            <td>
                    <code>4095</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Bits reserved for posix protections. Native fuchsia filesystems
are not required to set bits contained within <code>MODE_PROTECTION_MASK</code>,
but filesystems that wish to do so may refer to sys/stat.h for their
definitions.</p>

</td>
        </tr>
    <tr id="MODE_TYPE_BLOCK_DEVICE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=100">MODE_TYPE_BLOCK_DEVICE</a></td>
            <td>
                    <code>24576</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MODE_TYPE_DIRECTORY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=99">MODE_TYPE_DIRECTORY</a></td>
            <td>
                    <code>16384</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MODE_TYPE_FILE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=101">MODE_TYPE_FILE</a></td>
            <td>
                    <code>32768</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MODE_TYPE_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=98">MODE_TYPE_MASK</a></td>
            <td>
                    <code>1044480</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Bits indicating node type. The canonical mechanism to check
for a node type is to take 'mode', bitwise AND it with the
<code>MODE_TYPE_MASK</code>, and check exact equality against a mode type.</p>

</td>
        </tr>
    <tr id="MODE_TYPE_SERVICE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=103">MODE_TYPE_SERVICE</a></td>
            <td>
                    <code>65536</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MODE_TYPE_SOCKET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=102">MODE_TYPE_SOCKET</a></td>
            <td>
                    <code>49152</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MOVE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/inotify.fidl;l=47">MOVE</a></td>
            
            <td>
</td>
        </tr>
    <tr id="NODE_ATTRIBUTE_FLAG_CREATION_TIME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node.fidl;l=87">NODE_ATTRIBUTE_FLAG_CREATION_TIME</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The fields of 'attributes' which are used to update the Node are indicated
by the 'flags' argument.</p>

</td>
        </tr>
    <tr id="NODE_ATTRIBUTE_FLAG_MODIFICATION_TIME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/node.fidl;l=88">NODE_ATTRIBUTE_FLAG_MODIFICATION_TIME</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="OPEN_FLAGS_ALLOWED_WITH_NODE_REFERENCE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=42">OPEN_FLAGS_ALLOWED_WITH_NODE_REFERENCE</a></td>
            <td>
                    <code>46661632</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Binary OR of <code>OPEN_FLAG_DIRECTORY</code>, OPEN_FLAG_NOT_DIRECTORY, OPEN_FLAG_DESCRIBE, and
<code>OPEN_FLAG_NODE_REFERENCE</code>. Flags used when opening a node reference must fall within this mask.</p>

</td>
        </tr>
    <tr id="OPEN_FLAG_APPEND">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=26">OPEN_FLAG_APPEND</a></td>
            <td>
                    <code>1048576</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Seek to the end of the object before all writes.</p>

</td>
        </tr>
    <tr id="OPEN_FLAG_CREATE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=17">OPEN_FLAG_CREATE</a></td>
            <td>
                    <code>65536</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Create the object if it doesn't exist.</p>

</td>
        </tr>
    <tr id="OPEN_FLAG_CREATE_IF_ABSENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=19">OPEN_FLAG_CREATE_IF_ABSENT</a></td>
            <td>
                    <code>131072</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>(with Create) Fail if the object already exists.</p>

</td>
        </tr>
    <tr id="OPEN_FLAG_DESCRIBE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=45">OPEN_FLAG_DESCRIBE</a></td>
            <td>
                    <code>8388608</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Requests that an &quot;OnOpen&quot; event is sent to the interface request.
The event will contain a non-null NodeInfo if the open/clone is successful.</p>

</td>
        </tr>
    <tr id="OPEN_FLAG_DIRECTORY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=24">OPEN_FLAG_DIRECTORY</a></td>
            <td>
                    <code>524288</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Assert that the object to be opened is a directory.
Return an error if the target object is not a directory.</p>

</td>
        </tr>
    <tr id="OPEN_FLAG_NODE_REFERENCE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=39">OPEN_FLAG_NODE_REFERENCE</a></td>
            <td>
                    <code>4194304</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Open a reference to the object, not the object itself.
It is ONLY valid to pass the following flags together with <code>OPEN_FLAG_NODE_REFERENCE</code>:</p>
<ul>
<li><code>OPEN_FLAG_DIRECTORY</code></li>
<li><code>OPEN_FLAG_NOT_DIRECTORY</code></li>
<li><code>OPEN_FLAG_DESCRIBE</code>
otherwise an error is returned.
If an object is opened or cloned using this method, the resulting connection does not carry
any permission flags.
The resulting node allows a limited set of operations: <code>GetAttr</code>, <code>Clone</code>, <code>Close</code>, <code>Describe</code>,
and, if the node is a file, these extra operations: <code>GetFlags</code>, <code>SetFlags</code>.</li>
</ul>

</td>
        </tr>
    <tr id="OPEN_FLAG_NOT_DIRECTORY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=84">OPEN_FLAG_NOT_DIRECTORY</a></td>
            <td>
                    <code>33554432</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Assert that the object to be opened is not a directory.
Return an error if the target object is a directory.</p>

</td>
        </tr>
    <tr id="OPEN_FLAG_NO_REMOTE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=28">OPEN_FLAG_NO_REMOTE</a></td>
            <td>
                    <code>2097152</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>If the object is a mount point, open the local directory.</p>

</td>
        </tr>
    <tr id="OPEN_FLAG_POSIX_DEPRECATED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=49">OPEN_FLAG_POSIX_DEPRECATED</a></td>
            <td>
                    <code>16777216</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>DO NOT USE. In process of being removed.
TODO(fxbug.dev/81185): Remove when all clients have updated to the latest SDK.</p>
<p><b>DEPRECATED </b>- Temporary flag used by servers to maintain binary compatibility with clients.</p>
</td>
        </tr>
    <tr id="OPEN_FLAG_POSIX_EXECUTABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=81">OPEN_FLAG_POSIX_EXECUTABLE</a></td>
            <td>
                    <code>268435456</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Specify this flag to request POSIX-compatibility with respect to execute permission handling.
Currently, it affects permission handling specifically during Open:</p>
<ul>
<li>If the target path is a directory, the rights on the new connection expand to include
<code>OPEN_RIGHT_EXECUTABLE</code> if and only if the current connection and all intermediate mount
points are executable.</li>
<li>Otherwise, this flag is ignored. It is an access denied error to request more rights
than those on the current connection, or any intermediate mount points.</li>
</ul>
<p>If this flag is omitted, opening always uses the requested rights, failing the operation with
access denied error if requested rights exceeds the rights attached to the current connection.</p>
<p>If the requesting connection is read-only and the requested rights are read-only, the flag
may be ignored by the server, and is not forwarded downstream. This is an implementation detail,
necessary to enforce hierarchical permissions across mount points, and should have no effect
on the expected behavior for clients.</p>

</td>
        </tr>
    <tr id="OPEN_FLAG_POSIX_WRITABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=65">OPEN_FLAG_POSIX_WRITABLE</a></td>
            <td>
                    <code>134217728</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Specify this flag to request POSIX-compatibility with respect to write permission handling.
Currently, it affects permission handling specifically during Open:</p>
<ul>
<li>If the target path is a directory, the rights on the new connection expand to include
<code>OPEN_RIGHT_WRITABLE</code> if and only if the current connection and all intermediate mount points
are writable.</li>
<li>Otherwise, this flag is ignored. It is an access denied error to request more rights
than those on the current connection, or any intermediate mount points.</li>
</ul>
<p>If this flag is omitted, opening always uses the requested rights, failing the operation with
access denied error if requested rights exceeds the rights attached to the current connection.</p>
<p>If the requesting connection is read-only and the requested rights are read-only, the flag
may be ignored by the server, and is not forwarded downstream. This is an implementation detail,
necessary to enforce hierarchical permissions across mount points, and should have no effect
on the expected behavior for clients.</p>

</td>
        </tr>
    <tr id="OPEN_FLAG_TRUNCATE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=21">OPEN_FLAG_TRUNCATE</a></td>
            <td>
                    <code>262144</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Truncate the object before usage.</p>

</td>
        </tr>
    <tr id="OPEN_RIGHT_EXECUTABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=14">OPEN_RIGHT_EXECUTABLE</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Connection can map target object executable.</p>

</td>
        </tr>
    <tr id="OPEN_RIGHT_READABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=10">OPEN_RIGHT_READABLE</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Can read from target object.</p>

</td>
        </tr>
    <tr id="OPEN_RIGHT_WRITABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=12">OPEN_RIGHT_WRITABLE</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Can write to target object.</p>

</td>
        </tr>
    <tr id="RW_STAR_DIR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/rights-abilities.fidl;l=54">RW_STAR_DIR</a></td>
            
            <td><p>Alias for directory permission alias rw*</p>

</td>
        </tr>
    <tr id="RX_STAR_DIR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/rights-abilities.fidl;l=58">RX_STAR_DIR</a></td>
            
            <td><p>Alias for directory permission alias rx*</p>

</td>
        </tr>
    <tr id="R_STAR_DIR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/rights-abilities.fidl;l=50">R_STAR_DIR</a></td>
            
            <td><p>Alias for directory permission alias r*</p>

</td>
        </tr>
    <tr id="VMO_FLAG_EXACT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file.fidl;l=31">VMO_FLAG_EXACT</a></td>
            <td>
                    <code>131072</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Require an exact (non-cloned) handle to the underlying VMO.
The request should fail if a handle to the exact VMO is not returned.
May not be supplied with <code>VMO_FLAG_PRIVATE</code>.</p>

</td>
        </tr>
    <tr id="VMO_FLAG_EXEC">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file.fidl;l=21">VMO_FLAG_EXEC</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Requests that the VMO be executable.</p>

</td>
        </tr>
    <tr id="VMO_FLAG_PRIVATE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file.fidl;l=26">VMO_FLAG_PRIVATE</a></td>
            <td>
                    <code>65536</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Require a copy-on-write clone of the underlying VMO.
The request should fail if the VMO is not cloned.
May not be supplied with fuchsia_io_<code>VMO_FLAG_EXACT</code>.</p>

</td>
        </tr>
    <tr id="VMO_FLAG_READ">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file.fidl;l=15">VMO_FLAG_READ</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Requests that the VMO be readable.</p>

</td>
        </tr>
    <tr id="VMO_FLAG_WRITE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file.fidl;l=18">VMO_FLAG_WRITE</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Requests that the VMO be writable.</p>

</td>
        </tr>
    <tr id="WATCH_EVENT_ADDED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=135">WATCH_EVENT_ADDED</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Indicates a node has been created (either new or moved) into a directory.</p>

</td>
        </tr>
    <tr id="WATCH_EVENT_DELETED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=133">WATCH_EVENT_DELETED</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Indicates the directory being watched has been deleted.</p>

</td>
        </tr>
    <tr id="WATCH_EVENT_EXISTING">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=139">WATCH_EVENT_EXISTING</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Identifies a node already existed in the directory when watching started.</p>

</td>
        </tr>
    <tr id="WATCH_EVENT_IDLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=141">WATCH_EVENT_IDLE</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Identifies that no more <code>WATCH_EVENT_EXISTING</code> events will be sent.</p>

</td>
        </tr>
    <tr id="WATCH_EVENT_REMOVED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=137">WATCH_EVENT_REMOVED</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Identifies a node has been removed (either deleted or moved) from the directory.</p>

</td>
        </tr>
    <tr id="WATCH_MASK_ADDED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=146">WATCH_MASK_ADDED</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Used by <code>Directory.Watch</code>. Requests transmission of <code>WATCH_EVENT_ADDED</code>.</p>

</td>
        </tr>
    <tr id="WATCH_MASK_ALL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=154">WATCH_MASK_ALL</a></td>
            <td>
                    <code>31</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Used by <code>Directory.Watch</code>. Requests transmission of all watcher events.</p>

</td>
        </tr>
    <tr id="WATCH_MASK_DELETED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=144">WATCH_MASK_DELETED</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Used by <code>Directory.Watch</code>. Requests transmission of <code>WATCH_EVENT_DELETED</code>.</p>

</td>
        </tr>
    <tr id="WATCH_MASK_EXISTING">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=150">WATCH_MASK_EXISTING</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Used by <code>Directory.Watch</code>. Requests transmission of <code>WATCH_EVENT_EXISTING</code>.</p>

</td>
        </tr>
    <tr id="WATCH_MASK_IDLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=152">WATCH_MASK_IDLE</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Used by <code>Directory.Watch</code>. Requests transmission of <code>WATCH_EVENT_IDLE</code>.</p>

</td>
        </tr>
    <tr id="WATCH_MASK_REMOVED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/directory.fidl;l=148">WATCH_MASK_REMOVED</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Used by <code>Directory.Watch</code>. Requests transmission of <code>WATCH_EVENT_REMOVED</code>.</p>

</td>
        </tr>
    <tr id="W_STAR_DIR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/rights-abilities.fidl;l=62">W_STAR_DIR</a></td>
            
            <td><p>Alias for directory permission alias w*</p>

</td>
        </tr>
    <tr id="X_STAR_DIR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/rights-abilities.fidl;l=66">X_STAR_DIR</a></td>
            
            <td><p>Alias for directory permission alias x*</p>

</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Abilities">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/rights-abilities.fidl;l=83">Abilities</a></td>
            <td>
                <code>fuchsia.io/Operations</code></td>
            <td><p>Abilities are properties intrinsic to a node. They specify which operations
are supported by it.</p>
<p>Invoking an operation without corresponding support in the node results in a
<code>ZX_ERR_NOT_SUPPORTED</code> error.
Note that if both the access denied and the not supported error conditions
apply, the access denied case takes precedence.</p>

</td>
        </tr><tr id="Id">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/io.fidl;l=70">Id</a></td>
            <td>
                <code>uint64</code></td>
            <td><p>The type to identify a node, if the implementation supports some notion of
unique node ID.</p>
<h2>Uniqueness Guarantees</h2>
<p>A client is usually presented with a directory tree that is the result
of composing together multiple backing implementation instances. An ID
would be unique within the corresponding instance only.
Their boundaries are rather implicit on Fuchsia, as a result of
transparently-forwarding directory proxies. It could be common for a client
to observe identical <code>Id</code>s when traversing a directory tree, when it
encounters nodes from different backing instances. Therefore, the ID is best
used for debugging and informational purposes.</p>
<p>If the implementation also supports <a class='link' href='../fuchsia.fs/'>fuchsia.fs</a>/<a class='link' href='../fuchsia.fs/#Query'>Query</a>, the
<a class='link' href='../fuchsia.fs/'>fuchsia.fs</a>/<a class='link' href='../fuchsia.fs/#FilesystemInfo.fs_id'>FilesystemInfo.fs_id</a> field may be used to disambiguate IDs
from different backing instances.</p>

</td>
        </tr><tr id="Name">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/io.fidl;l=23">Name</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_NAME_LENGTH'>MAX_NAME_LENGTH</a></code>]</td>
            <td><p>The type for the name of a node, i.e. a single path component.
E.g. <code>foo</code></p>
<h2>Invariants</h2>
<p>A valid node name must meet the following criteria:</p>
<ul>
<li>It cannot be longer than <a class='link' href='#MAX_NAME_LENGTH'>MAX_NAME_LENGTH</a>.</li>
<li>It cannot be empty.</li>
<li>It cannot be &quot;..&quot; (dot-dot).</li>
<li>It cannot be &quot;.&quot; (single dot).</li>
<li>It cannot contain &quot;/&quot;.</li>
<li>It cannot contain embedded NUL.</li>
</ul>

</td>
        </tr><tr id="Path">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/io.fidl;l=44">Path</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_PATH_LENGTH'>MAX_PATH_LENGTH</a></code>]</td>
            <td><p>A path is a string of one or more components, separated by &quot;/&quot;.
E.g. <code>foo/bar/baz</code></p>
<h2>Invariants</h2>
<p>A valid path must meet the following criteria:</p>
<ul>
<li>It cannot be empty.</li>
<li>It cannot be longer than <a class='link' href='#MAX_PATH_LENGTH'>MAX_PATH_LENGTH</a>.</li>
<li>It cannot have a leading &quot;/&quot;.</li>
<li>It cannot have a trailing &quot;/&quot;.</li>
<li>Each component must be a valid <a class='link' href='#Name'>Name</a>.</li>
</ul>
<p>Paths should be transformed into their canonical forms at client side.
For example, a client should convert <code>&quot;foo/bar/.././baz/&quot;</code> to <code>&quot;foo/baz&quot;</code>
before using it as a path.</p>

</td>
        </tr><tr id="Rights">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/rights-abilities.fidl;l=74">Rights</a></td>
            <td>
                <code>fuchsia.io/Operations</code></td>
            <td><p>Rights are properties specific to a connection. They limit which operations
are allowed on a connection.</p>
<p>Invoking an operation without the corresponding right results in a
<code>ZX_ERR_ACCESS_DENIED</code> error.</p>

</td>
        </tr><tr id="Token">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/io.fidl;l=51">Token</a></td>
            <td>
                <code>zx/handle</code></td>
            <td><p>The type to identify a connection to a node.
It represents a capability: a reference to a node with associated rights.</p>

</td>
        </tr><tr id="Transfer">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io/file2.fidl;l=15">Transfer</a></td>
            <td>
                <code>vector</code>[<code><a class='link' href='#MAX_TRANSFER_SIZE'>MAX_TRANSFER_SIZE</a></code>]</td>
            <td><p>The byte vector type used for read/write operations.</p>

</td>
        </tr></table>

