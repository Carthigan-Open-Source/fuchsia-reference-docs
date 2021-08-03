<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.block.verified



## **PROTOCOLS**

## DeviceManager {#DeviceManager}
*Defined in [fuchsia.hardware.block.verified/devicemanager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.verified/devicemanager.fidl;l=63)*

<p>An interface to the block-verified driver, as bound to a single block
device with a block-verified-formatted superblock.  When bound, the device
starts out in <code>closed</code> mode.  Before use, block-verified devices must first
be placed into either <code>authoring</code> mode, by calling <code>OpenForWrite</code>, or into
<code>verified-read</code> mode, by calling <code>OpenForVerifiedRead</code>.</p>
<p>This protocol allows the caller to make requests to open the device in
either mode, as well as a way to seal a device and receive a cryptographic
representation of the contents of the device which, if presented to
<code>OpenForVerifiedRead</code>, ensures any contents read from the <code>verified</code> child
device will match those last written while in <code>authoring</code> mode.</p>


### Close {#DeviceManager.Close}

<p>Requests that the device in either <code>authoring</code> mode or <code>verified-read</code> mode
unbind any child devices and return to <code>closed</code> mode.
Returns <code>ZX_ERR_BAD_STATE</code> if the device is not in <code>authoring</code> or
<code>verified-read</code> mode at the time of the call.
On success, the device does the following:</p>
<ul>
<li>If the device was in <code>authoring</code> mode, removes the child <code>mutable</code> device</li>
<li>If the device was in <code>verified-read</code> mode, removes the child <code>verified</code> device</li>
<li>Enters <code>closed</code> mode.</li>
<li>Returns from this call</li>
</ul>


#### Request {#DeviceManager.Close_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DeviceManager.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DeviceManager_Close_Result'>DeviceManager_Close_Result</a></code>
            </td>
        </tr></table>

### CloseAndGenerateSeal {#DeviceManager.CloseAndGenerateSeal}

<p>Requests that the device in <code>authoring</code> mode:</p>
<ul>
<li>unbind the child device named <code>mutable</code></li>
<li>regenerate the integrity data necessary to provide the guarantees
expected by <code>OpenForVerifiedRead</code></li>
<li>flush all writes to the underlying block device</li>
<li>switch to <code>closed</code> mode</li>
<li>return a <code>Seal</code> that can be used to ensure that any data read in the
future from this device matches that which was written prior to this
particular call of <code>CloseAndGenerateSeal</code>.</li>
</ul>
<p>If the device was not in &quot;authoring&quot; mode at the time of the call, this
function will return <code>ZX_ERR_BAD_STATE</code> and have no visible side effects.</p>
<p>If the underlying block device returns a failure while regenerating
integrity data or flushing writes, the device will enter the <code>failed</code> mode
and this call will propagate that error.</p>
<p>On success, the returned <code>seal</code> will contain a hash of the device
superblock that should be stored in tamper-proof storage, so it can be
retrieved and presented in a future <code>OpenForVerifiedRead</code> call.</p>


#### Request {#DeviceManager.CloseAndGenerateSeal_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DeviceManager.CloseAndGenerateSeal_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DeviceManager_CloseAndGenerateSeal_Result'>DeviceManager_CloseAndGenerateSeal_Result</a></code>
            </td>
        </tr></table>

### OpenForVerifiedRead {#DeviceManager.OpenForVerifiedRead}

<p>Requests that the device verify that the provided <code>config</code> matches the
one on disk, and that the given <code>seal</code> covers the content of the
superblock.  If all match as expected, then the device will bind a child
device named <code>verified</code> which speaks the <code>fuchsia.hardware.block</code>
protocol and enter the <code>verified-read</code> mode.  Reads issued to the
<code>verified</code> block device will either successfully return the same content
as the <code>mutable</code> block device would have returned at the time the volume
was authored, or return a failure.  That is to say: modifying the
underlying storage will cause the <code>verified</code> device to return read
failures for any modified blocks as <code>ZX_ERR_IO_DATA_INTEGRITY</code> rather
than data other than what was present at the time <code>CloseAndGenerateSeal</code>
was called.</p>
<ul>
<li>Returns <code>ZX_ERR_BAD_STATE</code> if the device was not in the <code>closed</code>
state at the time of the call</li>
<li>Returns <code>ZX_ERR_INVALID_ARGS</code> if <code>config</code> lacks either <code>hash_function</code> or <code>block_size</code></li>
<li>Returns <code>ZX_ERR_INVALID_ARGS</code> if <code>seal</code> is of an unrecognized variant</li>
<li>Returns <code>ZX_ERR_IO_DATA_INTEGRITY</code> if the <code>seal</code> provided is inconsistent with
the superblock, or if the properties in <code>config</code> are inconsistent with the
configuration data stored in the superblock on the underlying block device.</li>
<li>Returns the underlying I/O error code if the underlying block device
returns an error.</li>
</ul>
<p>On success, the device binds a child device <code>verified</code>, enters
<code>verified-read</code> mode, and returns from this call.</p>


#### Request {#DeviceManager.OpenForVerifiedRead_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#Config'>Config</a></code>
            </td>
        </tr><tr>
            <td><code>seal</code></td>
            <td>
                <code><a class='link' href='#Seal'>Seal</a></code>
            </td>
        </tr></table>


#### Response {#DeviceManager.OpenForVerifiedRead_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DeviceManager_OpenForVerifiedRead_Result'>DeviceManager_OpenForVerifiedRead_Result</a></code>
            </td>
        </tr></table>

### OpenForWrite {#DeviceManager.OpenForWrite}

<p>Requests that the driver format the underlying block device as described
by the parameters in <code>config</code>, and enter <code>authoring</code> mode.
If <code>config</code> has any unpopulated fields, or those fields contain enum
values that are not known to this version of the driver, this method
will return <code>ZX_ERR_INVALID_ARGS</code>.
If the device was not in <code>closed</code> mode at the time of the call, this
method will return <code>ZX_ERR_BAD_STATE</code>.
If the underlying block device returns an error, this method will return
that same error code.
On success, the driver will enter <code>authoring</code> mode, expose a child
device named <code>mutable</code> which speaks the <code>fuchsia.hardware.block</code>
protocol in the device tree, then return.</p>


#### Request {#DeviceManager.OpenForWrite_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#Config'>Config</a></code>
            </td>
        </tr></table>


#### Response {#DeviceManager.OpenForWrite_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DeviceManager_OpenForWrite_Result'>DeviceManager_OpenForWrite_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### DeviceManager_CloseAndGenerateSeal_Response  {#DeviceManager_CloseAndGenerateSeal_Response data-text="DeviceManager_CloseAndGenerateSeal_Response"}
*Defined in [fuchsia.hardware.block.verified/devicemanager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.verified/devicemanager.fidl;l=100)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeviceManager_CloseAndGenerateSeal_Response.seal">
            <td><code>seal</code></td>
            <td>
                <code><a class='link' href='#Seal'>Seal</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DeviceManager_Close_Response  {#DeviceManager_Close_Response data-text="DeviceManager_Close_Response"}
*Defined in [fuchsia.hardware.block.verified/devicemanager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.verified/devicemanager.fidl;l=143)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### DeviceManager_OpenForVerifiedRead_Response  {#DeviceManager_OpenForVerifiedRead_Response data-text="DeviceManager_OpenForVerifiedRead_Response"}
*Defined in [fuchsia.hardware.block.verified/devicemanager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.verified/devicemanager.fidl;l=132)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### DeviceManager_OpenForWrite_Response  {#DeviceManager_OpenForWrite_Response data-text="DeviceManager_OpenForWrite_Response"}
*Defined in [fuchsia.hardware.block.verified/devicemanager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.verified/devicemanager.fidl;l=78)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Sha256Seal  {#Sha256Seal data-text="Sha256Seal"}
*Defined in [fuchsia.hardware.block.verified/devicemanager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.verified/devicemanager.fidl;l=39)*

<p>A cryptographic seal of the superblock generated with the SHA256 hash function</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Sha256Seal.superblock_hash">
            <td><code>superblock_hash</code></td>
            <td>
                <code>uint8[32]</code>
            </td>
            <td><p>SHA256 hash of superblock</p>

</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### BlockSize [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BlockSize}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.block.verified/devicemanager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.verified/devicemanager.fidl;l=17)*

<p>The block size this device is expected to see in its backing storage, which
impacts hash tree layout and total available data size.  At present, the only
supported block size is blocks of 4096 bytes.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BlockSize.SIZE_4096">
            <td><code>SIZE_4096</code></td>
            <td><code>1</code></td>
            <td><p>Blocks of 4096 bytes each</p>

</td>
        </tr></table>

### HashFunction [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#HashFunction}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.block.verified/devicemanager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.verified/devicemanager.fidl;l=10)*

<p>Hash function to use in the Merkle tree that verifies content.  At present,
the only supported value for this field is SHA256.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="HashFunction.SHA256">
            <td><code>SHA256</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### Config  {#Config data-text="Config"}


*Defined in [fuchsia.hardware.block.verified/devicemanager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.verified/devicemanager.fidl;l=29)*

<p>Properties of the device that must be decided upon in advance by the client.
A Config must be presented to the device whenver the user wants to open it
in any mode.
<code>block_size</code> affects how much or little data we authenticate as a unit, which
affects the number of hashes that fit into a block, which affects the
number of blocks needed to store integrity information, which affects overall
on-disk layout.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Config.hash_function">
            <td>1</td>
            <td><code>hash_function</code></td>
            <td>
                <code><a class='link' href='#HashFunction'>HashFunction</a></code>
            </td>
            <td><p>Which hash function to use throughout the Merkle tree and when generating
a Seal over the superblock.</p>

</td>
        </tr><tr id="Config.block_size">
            <td>2</td>
            <td><code>block_size</code></td>
            <td>
                <code><a class='link' href='#BlockSize'>BlockSize</a></code>
            </td>
            <td><p>Size of each block in the Merkle tree.</p>

</td>
        </tr></table>



## **UNIONS**

### DeviceManager_CloseAndGenerateSeal_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DeviceManager_CloseAndGenerateSeal_Result data-text="DeviceManager_CloseAndGenerateSeal_Result"}
*Defined in [fuchsia.hardware.block.verified/devicemanager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.verified/devicemanager.fidl;l=100)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DeviceManager_CloseAndGenerateSeal_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DeviceManager_CloseAndGenerateSeal_Response'>DeviceManager_CloseAndGenerateSeal_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DeviceManager_CloseAndGenerateSeal_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DeviceManager_Close_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DeviceManager_Close_Result data-text="DeviceManager_Close_Result"}
*Defined in [fuchsia.hardware.block.verified/devicemanager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.verified/devicemanager.fidl;l=143)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DeviceManager_Close_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DeviceManager_Close_Response'>DeviceManager_Close_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DeviceManager_Close_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DeviceManager_OpenForVerifiedRead_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DeviceManager_OpenForVerifiedRead_Result data-text="DeviceManager_OpenForVerifiedRead_Result"}
*Defined in [fuchsia.hardware.block.verified/devicemanager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.verified/devicemanager.fidl;l=132)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DeviceManager_OpenForVerifiedRead_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DeviceManager_OpenForVerifiedRead_Response'>DeviceManager_OpenForVerifiedRead_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DeviceManager_OpenForVerifiedRead_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DeviceManager_OpenForWrite_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DeviceManager_OpenForWrite_Result data-text="DeviceManager_OpenForWrite_Result"}
*Defined in [fuchsia.hardware.block.verified/devicemanager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.verified/devicemanager.fidl;l=78)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DeviceManager_OpenForWrite_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DeviceManager_OpenForWrite_Response'>DeviceManager_OpenForWrite_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DeviceManager_OpenForWrite_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Seal [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Seal data-text="Seal"}
*Defined in [fuchsia.hardware.block.verified/devicemanager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.verified/devicemanager.fidl;l=48)*

<p>Data representing a cryptographic seal of the contents of the device.
This currently contains the hash of the superblock, and the superblock
contains the expected dimensions of the device and the root hash of the
integrity information Merkle tree</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Seal.sha256">
            <td><code>sha256</code></td>
            <td>
                <code><a class='link' href='#Sha256Seal'>Sha256Seal</a></code>
            </td>
            <td>
</td>
        </tr></table>







