<link rel="stylesheet" href="../style.css" />

[TOC]

# test.identity



## **PROTOCOLS**

## MockPartition {#MockPartition}
*Defined in [test.identity/block.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/bin/password_authenticator/block.test.fidl;l=14)*

<p>A protocol that helps mock the behavior of devhost block devices,
which have a hand-written method of protocol switching.
Composing all of the desired protocols is the easier and safer
way to mock this behavior.</p>


### AdvisoryLock {#MockPartition.AdvisoryLock}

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


#### Request {#MockPartition.AdvisoryLock_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#AdvisoryLockRequest'>AdvisoryLockRequest</a></code>
            </td>
        </tr></table>


#### Response {#MockPartition.AdvisoryLock_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#AdvisoryLocking_AdvisoryLock_Result'>AdvisoryLocking_AdvisoryLock_Result</a></code>
            </td>
        </tr></table>

### AttachVmo {#MockPartition.AttachVmo}

<p>Attaches a VMO to the currently running FIFO server.</p>


#### Request {#MockPartition.AttachVmo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response {#MockPartition.AttachVmo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>vmoid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.block/'>fuchsia.hardware.block</a>/<a class='link' href='../fuchsia.hardware.block/#VmoId'>VmoId</a>?</code>
            </td>
        </tr></table>

### Bind {#MockPartition.Bind}

<p>Attempt to bind the requested driver to this device. This should just be the name of the
shared object for the driver e.g. &quot;fvm.so&quot;. A full path can be specified but this is
deprecated.</p>


#### Request {#MockPartition.Bind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>driver</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>


#### Response {#MockPartition.Bind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#Controller_Bind_Result'>Controller_Bind_Result</a></code>
            </td>
        </tr></table>

### Clone {#MockPartition.Clone}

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


#### Request {#MockPartition.Clone_Request}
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
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node'>Node</a>&gt;</code>
            </td>
        </tr></table>



### Close {#MockPartition.Close}

<p>Terminates connection with object.</p>
<p>This method does not require any rights.</p>


#### Request {#MockPartition.Close_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Close2 {#MockPartition.Close2}

<p>Terminates connection with object.</p>
<p>This method does not require any rights.</p>


#### Request {#MockPartition.Close2_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.Close2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node_Close2_Result'>Node_Close2_Result</a></code>
            </td>
        </tr></table>

### CloseFifo {#MockPartition.CloseFifo}

<p>Shuts down the fifo server, waiting for it to be ready to be started again.</p>
<p>When this method returns, a client may safely invoke GetFifo to acquire
a new connection to the block server, without being told that a server
is already serving requests on a different fifo.</p>
<p>If, instead of invoking &quot;CloseFifo&quot;, a client merely closes their fifo,
the server automatically cleans up all resources anyway. In this case,
however, the client will have no guarantee that the next invocation of
&quot;GetFifo&quot; will return a connection successfully.</p>


#### Request {#MockPartition.CloseFifo_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.CloseFifo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigureAutoSuspend {#MockPartition.ConfigureAutoSuspend}

<p>Configure autosuspend of device to this deepest sleep state.</p>


#### Request {#MockPartition.ConfigureAutoSuspend_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enable</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>requested_deepest_sleep_state</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#DevicePowerState'>DevicePowerState</a></code>
            </td>
        </tr></table>


#### Response {#MockPartition.ConfigureAutoSuspend_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Describe {#MockPartition.Describe}

<p>Returns extra information about the type of the object.
If the <code>Describe</code> operation fails, the connection is closed.</p>
<p>This method does not require any rights.</p>


#### Request {#MockPartition.Describe_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.Describe_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeInfo'>NodeInfo</a></code>
            </td>
        </tr></table>

### Describe2 {#MockPartition.Describe2}

<p>Returns extra connection information and auxiliary handles.</p>
<ul>
<li><code>query</code> specifies the fields in <code>ConnectionInfo</code> that the caller is
interested in.</li>
</ul>
<ul>
<li><code>info</code> see <a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#ConnectionInfo'>ConnectionInfo</a> for details on the fields.</li>
</ul>
<p>When all known bits in <code>query</code> are set, the return value matches
the one from <a class='link' href='#OnConnectionInfo'>OnConnectionInfo</a>, as if the caller requested that event
using <a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>.</p>
<p>If the <code>Describe</code> operation fails, the connection is closed with the
associated error.</p>
<p>This method does not require any rights.</p>


#### Request {#MockPartition.Describe2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ConnectionInfoQuery'>ConnectionInfoQuery</a></code>
            </td>
        </tr></table>


#### Response {#MockPartition.Describe2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### GetAttr {#MockPartition.GetAttr}

<p>Acquires information about the node.</p>
<p>This method does not require any rights.</p>


#### Request {#MockPartition.GetAttr_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.GetAttr_Response}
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
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeAttributes'>NodeAttributes</a></code>
            </td>
        </tr></table>

### GetAttributes {#MockPartition.GetAttributes}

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


#### Request {#MockPartition.GetAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeAttributesQuery'>NodeAttributesQuery</a></code>
            </td>
        </tr></table>


#### Response {#MockPartition.GetAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node_GetAttributes_Result'>Node_GetAttributes_Result</a></code>
            </td>
        </tr></table>

### GetBackingMemory {#MockPartition.GetBackingMemory}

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


#### Request {#MockPartition.GetBackingMemory_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#VmoFlags'>VmoFlags</a></code>
            </td>
        </tr></table>


#### Response {#MockPartition.GetBackingMemory_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#File_GetBackingMemory_Result'>File_GetBackingMemory_Result</a></code>
            </td>
        </tr></table>

### GetBuffer {#MockPartition.GetBuffer}

<p>Acquires a buffer representing this file, if there is one, with the
requested access rights.</p>
<p><code>flags</code> may be any of <code>VMO_FLAG_*</code>.</p>
<p>This method requires following rights:</p>
<ul>
<li><code>OPEN_RIGHT_WRITABLE</code> if <code>flags</code> includes <code>VMO_FLAG_WRITE</code>.</li>
<li><code>OPEN_RIGHT_READABLE</code> if <code>flags</code> includes <code>VMO_FLAG_READ</code> or <code>VMO_FLAG_EXEC</code>.</li>
<li><code>OPEN_RIGHT_EXECUTABLE</code> if <code>flags</code> includes <code>VMO_FLAG_EXEC</code>.</li>
</ul>


#### Request {#MockPartition.GetBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#MockPartition.GetBuffer_Response}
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

### GetCurrentPerformanceState {#MockPartition.GetCurrentPerformanceState}

<p>Gets the current performance state of the device.
out_state is the state_id published via GetDevicePerformanceStates.
If the device is in non-working state, this will be the performance
state that the device will be in, after it is resumed.</p>


#### Request {#MockPartition.GetCurrentPerformanceState_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.GetCurrentPerformanceState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>out_state</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetDeviceName {#MockPartition.GetDeviceName}

<p>Return the name of the device</p>


#### Request {#MockPartition.GetDeviceName_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.GetDeviceName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>

### GetDevicePerformanceStates {#MockPartition.GetDevicePerformanceStates}

<p>Gets the device performance states. Used by the system wide power manager
to manage power for this device.</p>


#### Request {#MockPartition.GetDevicePerformanceStates_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.GetDevicePerformanceStates_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>states</code></td>
            <td>
                <code>[20]</code>
            </td>
        </tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetDevicePowerCaps {#MockPartition.GetDevicePowerCaps}

<p>Gets the device power capabilities. Used by the system wide power manager
to manage power for this device.</p>


#### Request {#MockPartition.GetDevicePowerCaps_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.GetDevicePowerCaps_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#Controller_GetDevicePowerCaps_Result'>Controller_GetDevicePowerCaps_Result</a></code>
            </td>
        </tr></table>

### GetDriverName {#MockPartition.GetDriverName}

<p>Return the name of the driver managing this the device</p>


#### Request {#MockPartition.GetDriverName_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.GetDriverName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>

### GetFifo {#MockPartition.GetFifo}

<p>Sets up a FIFO-based server on the block device; acquire the handle to it.</p>


#### Request {#MockPartition.GetFifo_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.GetFifo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>fifo</code></td>
            <td>
                <code>handle&lt;fifo&gt;?</code>
            </td>
        </tr></table>

### GetFlags {#MockPartition.GetFlags}

<p>Acquires the <code>Directory.Open</code> rights and flags used to access this file.</p>
<p>This method does not require any rights.</p>


#### Request {#MockPartition.GetFlags_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.GetFlags_Response}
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

### GetInfo {#MockPartition.GetInfo}

<p>Get information about the underlying block device.</p>


#### Request {#MockPartition.GetInfo_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.GetInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.block/'>fuchsia.hardware.block</a>/<a class='link' href='../fuchsia.hardware.block/#BlockInfo'>BlockInfo</a>?</code>
            </td>
        </tr></table>

### GetInstanceGuid {#MockPartition.GetInstanceGuid}

<p>Gets the instance GUID of the partition (if one exists).
If the partition has no instance GUID, ZX_ERR_NOT_SUPPORTED is returned.</p>


#### Request {#MockPartition.GetInstanceGuid_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.GetInstanceGuid_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>guid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.block.partition/'>fuchsia.hardware.block.partition</a>/<a class='link' href='../fuchsia.hardware.block.partition/#GUID'>GUID</a>?</code>
            </td>
        </tr></table>

### GetMinDriverLogSeverity {#MockPartition.GetMinDriverLogSeverity}

<p>Return the current logging flags for this device's driver</p>


#### Request {#MockPartition.GetMinDriverLogSeverity_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.GetMinDriverLogSeverity_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>severity</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetName {#MockPartition.GetName}

<p>Gets the name of the partition (if one exists).
If the partition has no name, ZX_ERR_NOT_SUPPORTED is returned.</p>


#### Request {#MockPartition.GetName_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.GetName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string[128]?</code>
            </td>
        </tr></table>

### GetPowerStateMapping {#MockPartition.GetPowerStateMapping}

<p>Get the mapping between system power states to device power states. Used by the system
wide power manager to manage power for this device.</p>


#### Request {#MockPartition.GetPowerStateMapping_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.GetPowerStateMapping_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#Controller_GetPowerStateMapping_Result'>Controller_GetPowerStateMapping_Result</a></code>
            </td>
        </tr></table>

### GetStats {#MockPartition.GetStats}

<p>Returns stats about the block device on the provided buffer and optionally
clears the counters.</p>


#### Request {#MockPartition.GetStats_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>clear</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#MockPartition.GetStats_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>stats</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.block/'>fuchsia.hardware.block</a>/<a class='link' href='../fuchsia.hardware.block/#BlockStats'>BlockStats</a>?</code>
            </td>
        </tr></table>

### GetTopologicalPath {#MockPartition.GetTopologicalPath}

<p>Return the topological path for this device</p>


#### Request {#MockPartition.GetTopologicalPath_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.GetTopologicalPath_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#Controller_GetTopologicalPath_Result'>Controller_GetTopologicalPath_Result</a></code>
            </td>
        </tr></table>

### GetTypeGuid {#MockPartition.GetTypeGuid}

<p>Gets the type GUID of the partition (if one exists).
If the partition has no type GUID, ZX_ERR_NOT_SUPPORTED is returned.</p>


#### Request {#MockPartition.GetTypeGuid_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.GetTypeGuid_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>guid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.block.partition/'>fuchsia.hardware.block.partition</a>/<a class='link' href='../fuchsia.hardware.block.partition/#GUID'>GUID</a>?</code>
            </td>
        </tr></table>

### IoToIo2Placeholder {#MockPartition.IoToIo2Placeholder}

<p>This message should never be sent or received.</p>
<p>This declaration exists to let keep the Rust bindings compiling as we add and remove
transitional elements from the fuchsia.io protocols. Without this declaration, the
users of the Rust bindings fail to compile when there aren't any transitional protocol
elements.</p>
<p><b>DEPRECATED </b></p>

#### Request {#MockPartition.IoToIo2Placeholder_Request}
&lt;EMPTY&gt;



### NodeGetFlags {#MockPartition.NodeGetFlags}

<p>Acquires the <code>Directory.Open</code> rights and flags used to access this file.</p>
<p>This method does not require any rights.
This method has the same functionality as GetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#MockPartition.NodeGetFlags_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.NodeGetFlags_Response}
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

### NodeSetFlags {#MockPartition.NodeSetFlags}

<p>Changes the <code>Directory.Open</code> flags used to access the file.
Supported flags which can be turned on / off:</p>
<ul>
<li><code>OPEN_FLAG_APPEND</code></li>
</ul>
<p>This method does not require any rights.
This method has the same functionality as SetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#MockPartition.NodeSetFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#MockPartition.NodeSetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### OnConnectionInfo {#MockPartition.OnConnectionInfo}

<p>An event produced eagerly by the server if requested by
<a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>. This event will be the
first message from the server, and is sent exactly once.</p>
<ul>
<li><code>info</code> See <a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#ConnectionInfo'>ConnectionInfo</a> for details on the fields.
All members should be present.</li>
</ul>
<p>Different from <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OnOpen'>OnOpen</a>, an error during open/reopen is
always manifested as an epitaph.</p>




#### Response {#MockPartition.OnConnectionInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### OnOpen {#MockPartition.OnOpen}

<p>An event produced eagerly by a FIDL server if requested by <code>OPEN_FLAG_DESCRIBE</code>.</p>
<p>Indicates the success or failure of the open operation, and optionally describes the
object. If the status is <code>ZX_OK</code>, <code>info</code> contains descriptive information about the object
(the same as would be returned by <code>Describe</code>).</p>




#### Response {#MockPartition.OnOpen_Response}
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
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeInfo'>NodeInfo</a>?</code>
            </td>
        </tr></table>

### Read {#MockPartition.Read}

<p>Reads up to <code>count</code> bytes at the seek offset.
The seek offset is moved forward by the number of bytes read.</p>
<p>This method requires the following rights: <code>OPEN_RIGHT_READABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>
<p>Returns <code>ZX_ERR_OUT_OF_RANGE</code> if <code>count</code> is greater than <code>MAX_BUF</code>.</p>


#### Request {#MockPartition.Read_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#MockPartition.Read_Response}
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

### Read2 {#MockPartition.Read2}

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


#### Request {#MockPartition.Read2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#MockPartition.Read2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#File_Read2_Result'>File_Read2_Result</a></code>
            </td>
        </tr></table>

### ReadAt {#MockPartition.ReadAt}

<p>Reads up to <code>count</code> bytes at the provided offset.
Does not affect the seek offset.</p>
<p>This method requires the following rights: <code>OPEN_RIGHT_READABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>
<p>Returns <code>ZX_ERR_OUT_OF_RANGE</code> if <code>count</code> is greater than <code>MAX_BUF</code>.</p>


#### Request {#MockPartition.ReadAt_Request}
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


#### Response {#MockPartition.ReadAt_Response}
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

### ReadAt2 {#MockPartition.ReadAt2}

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


#### Request {#MockPartition.ReadAt2_Request}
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


#### Response {#MockPartition.ReadAt2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#File_ReadAt2_Result'>File_ReadAt2_Result</a></code>
            </td>
        </tr></table>

### Rebind {#MockPartition.Rebind}

<p>This api will unbind all the children of this device and bind the
requested driver. If the driver is empty, it will autobind.
The Rebind will not return until the bind completes. The name is the same as for the Bind
call.</p>


#### Request {#MockPartition.Rebind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>driver</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>


#### Response {#MockPartition.Rebind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#Controller_Rebind_Result'>Controller_Rebind_Result</a></code>
            </td>
        </tr></table>

### RebindDevice {#MockPartition.RebindDevice}

<p>Rebinds the block device (if supported).</p>
<p>WARNING: This is only added for parity with block device ioctls;
this is going to move into the device FIDL API.</p>


#### Request {#MockPartition.RebindDevice_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.RebindDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Reopen {#MockPartition.Reopen}

<p>Creates another connection to the same node.</p>
<ul>
<li><code>options</code> options applicable to both <code>Open</code> and <code>Reopen</code>,
including negotiating protocol and restricting rights.
See <a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#ConnectionOptions'>ConnectionOptions</a>.</li>
<li><code>object_request</code> is the server end of a channel created for the new
connection. The caller may proceed to send messages on the
corresponding client end right away.</li>
</ul>
<p>For files, the cloned connection and the original connection have
independent seek offsets.</p>


#### Request {#MockPartition.Reopen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr><tr>
            <td><code>object_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### Resize {#MockPartition.Resize}

<p>Shrinks or grows the file size to 'length' bytes.</p>
<p>If file size is reduced by this operation, the extra trailing data'
is discarded.
If file size is increased by this operation, the extended area appears
as if it was zeroed.</p>
<p>This method requires the <a class='link' href='#Rights.WRITE_BYTES'>Rights.WRITE_BYTES</a> right.</p>


#### Request {#MockPartition.Resize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#MockPartition.Resize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#File_Resize_Result'>File_Resize_Result</a></code>
            </td>
        </tr></table>

### Resume {#MockPartition.Resume}

<p>Transition this device from a sleep state to a working state.
out_power_state is the power state the device is currently in.
out_perf_state is the performance state the device is currently in.</p>
<p>Returns ZX_OK, if resume is successful. out_power_state will be DEVICE_POWER_STATE_D0
out_perf_state will be the performance state that was previously set(if any) or
DEVICE_PERFORMANCE_STATE_P0.</p>
<p>Returns error, if the device is unable to resume successfully or unable to resume
to a previously set performance state(if any).
If out_power_state is DEVICE_POWER_STATE_D0, out_perf_state will have the actual
performance state the device is in.</p>
<p>Returns ZX_ERR_NOT_SUPPORTED if auto-suspend is configured/the resume hook is not
provided by the driver. The out_power_state and out_perf_state do not mean anything
in this case.</p>


#### Request {#MockPartition.Resume_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.Resume_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>out_power_state</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#DevicePowerState'>DevicePowerState</a></code>
            </td>
        </tr><tr>
            <td><code>out_perf_state</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### RunCompatibilityTests {#MockPartition.RunCompatibilityTests}

<p>Runs compatibility tests for the driver that binds to this device.
The <code>hook_wait_time</code> is the time that the driver expects to take for
each device hook in nanoseconds.
Returns whether the driver passed the compatibility check.</p>


#### Request {#MockPartition.RunCompatibilityTests_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>hook_wait_time</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response {#MockPartition.RunCompatibilityTests_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### ScheduleUnbind {#MockPartition.ScheduleUnbind}

<p>Disconnect this device and allow its parent to be bound again.
This may not complete before it returns.</p>


#### Request {#MockPartition.ScheduleUnbind_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.ScheduleUnbind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#Controller_ScheduleUnbind_Result'>Controller_ScheduleUnbind_Result</a></code>
            </td>
        </tr></table>

### Seek {#MockPartition.Seek}

<p>Moves the offset at which the next invocation of <code>Read()</code> or <code>Write()</code> will
occur.</p>
<p>This method does not require any rights.</p>


#### Request {#MockPartition.Seek_Request}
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
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#SeekOrigin'>SeekOrigin</a></code>
            </td>
        </tr></table>


#### Response {#MockPartition.Seek_Response}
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

### Seek2 {#MockPartition.Seek2}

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


#### Request {#MockPartition.Seek2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>origin</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#SeekOrigin'>SeekOrigin</a></code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response {#MockPartition.Seek2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#File_Seek2_Result'>File_Seek2_Result</a></code>
            </td>
        </tr></table>

### SetAttr {#MockPartition.SetAttr}

<p>Updates information about the node.
<code>flags</code> may be any of <code>NODE_ATTRIBUTE_FLAG_*</code>.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#MockPartition.SetAttr_Request}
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
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeAttributes'>NodeAttributes</a></code>
            </td>
        </tr></table>


#### Response {#MockPartition.SetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetFlags {#MockPartition.SetFlags}

<p>Changes the <code>Directory.Open</code> flags used to access the file.
Supported flags which can be turned on / off:</p>
<ul>
<li><code>OPEN_FLAG_APPEND</code></li>
</ul>
<p>This method does not require any rights.</p>


#### Request {#MockPartition.SetFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#MockPartition.SetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetMinDriverLogSeverity {#MockPartition.SetMinDriverLogSeverity}

<p>Set the logging flags for this device's driver.</p>


#### Request {#MockPartition.SetMinDriverLogSeverity_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>severity</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#MockPartition.SetMinDriverLogSeverity_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetPerformanceState {#MockPartition.SetPerformanceState}

<p>Set the performance state of this device to the requested performance state. This is only
called for the current device and none of the descendants are aware of the state
transition.
Returns ZX_OK if the device is not in working state. When the device resumes
from the non working state, it resumes to the requested performance state. out_state will
be same as the requested state. If the device fails to resume to the performance state
that was set, the resume will fail with an error.
Returns ZX_OK, if the device is in a working state and the performance state is changed to
requested_state successfully. out_state will be same as requested_state.
Returns error status, if switching to the requested_state was unsuccessful. out_state
is the state that the device is currently in.</p>


#### Request {#MockPartition.SetPerformanceState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>requested_state</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#MockPartition.SetPerformanceState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>out_state</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### Suspend {#MockPartition.Suspend}

<p>Transition this device from a working to a sleep state or from a sleep state to a deeper sleep
state.
On success, the out_state is same as requested_state.
On failure, the out_state is the state the device is currently in.</p>


#### Request {#MockPartition.Suspend_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>requested_state</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#DevicePowerState'>DevicePowerState</a></code>
            </td>
        </tr></table>


#### Response {#MockPartition.Suspend_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>out_state</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#DevicePowerState'>DevicePowerState</a></code>
            </td>
        </tr></table>

### Sync {#MockPartition.Sync}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method does not require any rights.</p>


#### Request {#MockPartition.Sync_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.Sync_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Sync2 {#MockPartition.Sync2}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method will return when the filesystem server has flushed the
relevant updates to the underlying media, but does not guarantee the
underlying media has persisted the information, nor that any information
is committed to hardware. Clients may use <code>Sync</code> to ensure ordering
between operations.</p>
<p>This method does not require any rights.</p>


#### Request {#MockPartition.Sync2_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.Sync2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node_Sync2_Result'>Node_Sync2_Result</a></code>
            </td>
        </tr></table>

### Truncate {#MockPartition.Truncate}

<p>Shrinks the file size to 'length' bytes.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#MockPartition.Truncate_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#MockPartition.Truncate_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### UnbindChildren {#MockPartition.UnbindChildren}

<p>This api will unbind all the children of this device synchronously.
This will avoid watching for device removal by the clients.</p>


#### Request {#MockPartition.UnbindChildren_Request}
&lt;EMPTY&gt;


#### Response {#MockPartition.UnbindChildren_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#Controller_UnbindChildren_Result'>Controller_UnbindChildren_Result</a></code>
            </td>
        </tr></table>

### UpdateAttributes {#MockPartition.UpdateAttributes}

<p>Updates information about the node.</p>
<ul>
<li><code>attributes</code> the presence of a table field in <code>attributes</code> indicates
the intent to update the corresponding attribute.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.UPDATE_ATTRIBUTES'>Rights.UPDATE_ATTRIBUTES</a> right.</p>


#### Request {#MockPartition.UpdateAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeAttributes2'>NodeAttributes2</a></code>
            </td>
        </tr></table>


#### Response {#MockPartition.UpdateAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node_UpdateAttributes_Result'>Node_UpdateAttributes_Result</a></code>
            </td>
        </tr></table>

### UpdatePowerStateMapping {#MockPartition.UpdatePowerStateMapping}

<p>Updates the mapping between system power states to device power states. Used by the system
wide power manager to manage power for this device</p>


#### Request {#MockPartition.UpdatePowerStateMapping_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mapping</code></td>
            <td>
                <code>[7]</code>
            </td>
        </tr></table>


#### Response {#MockPartition.UpdatePowerStateMapping_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device/'>fuchsia.device</a>/<a class='link' href='../fuchsia.device/#Controller_UpdatePowerStateMapping_Result'>Controller_UpdatePowerStateMapping_Result</a></code>
            </td>
        </tr></table>

### Write {#MockPartition.Write}

<p>Writes data at the seek offset.
The seek offset is moved forward by the number of bytes written.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#MockPartition.Write_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr></table>


#### Response {#MockPartition.Write_Response}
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

### Write2 {#MockPartition.Write2}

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


#### Request {#MockPartition.Write2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Transfer'>Transfer</a></code>
            </td>
        </tr></table>


#### Response {#MockPartition.Write2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#File_Write2_Result'>File_Write2_Result</a></code>
            </td>
        </tr></table>

### WriteAt {#MockPartition.WriteAt}

<p>Writes data to the provided offset.
Does not affect the seek offset.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#MockPartition.WriteAt_Request}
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


#### Response {#MockPartition.WriteAt_Response}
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

### WriteAt2 {#MockPartition.WriteAt2}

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


#### Request {#MockPartition.WriteAt2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Transfer'>Transfer</a></code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#MockPartition.WriteAt2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#File_WriteAt2_Result'>File_WriteAt2_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**













