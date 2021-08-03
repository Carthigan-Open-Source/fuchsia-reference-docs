<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.ramdisk



## **PROTOCOLS**

## Ramdisk {#Ramdisk}
*Defined in [fuchsia.hardware.ramdisk/ramdisk.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ramdisk/ramdisk.fidl;l=33)*

<p>The protocol for interacting with a instance of a ramdisk.</p>


### GetBlockCounts {#Ramdisk.GetBlockCounts}

<p>Returns the number of write requests since the last call to either
&quot;SleepAfter&quot; or &quot;Wake&quot;.</p>


#### Request {#Ramdisk.GetBlockCounts_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Ramdisk.GetBlockCounts_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>counts</code></td>
            <td>
                <code><a class='link' href='#BlockWriteCounts'>BlockWriteCounts</a>?</code>
            </td>
        </tr></table>

### Grow {#Ramdisk.Grow}

<p>Causes the ramdisk size to grow to <code>required_size</code> in bytes.
If <code>required_size</code> is smaller than the current size an error will be
returned. <code>required_size</code> must be a multiple of <code>block_size</code>.</p>


#### Request {#Ramdisk.Grow_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>new_size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Ramdisk.Grow_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetFlags {#Ramdisk.SetFlags}

<p>Sets any of the <code>RAMDISK_FLAG_*</code> flags.</p>


#### Request {#Ramdisk.SetFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Ramdisk.SetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SleepAfter {#Ramdisk.SleepAfter}

<p>Causes the ramdisk to sleep after <code>count</code> blocks are written successfully.
After <code>count</code> blocks are written, requests either wait for the ramdisk to
be awoken (if RESUME_ON_WAKE has been set), or begin failing immediately.</p>
<p>Resets the block counts being stored by the ramdisk.</p>


#### Request {#Ramdisk.SleepAfter_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Ramdisk.SleepAfter_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Wake {#Ramdisk.Wake}

<p>Wakes a ramdisk, if it was sleeping.</p>
<p>Resets the block counts being stored by the ramdisk.</p>


#### Request {#Ramdisk.Wake_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Ramdisk.Wake_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## RamdiskController {#RamdiskController}
*Defined in [fuchsia.hardware.ramdisk/ramdisk.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ramdisk/ramdisk.fidl;l=91)*



### Create {#RamdiskController.Create}

<p>Initializes a new Ramdisk instance with the provided block size and block count.
Takes an optional <code>type_guid</code>, which may be queried from the ramdisk instance.</p>


#### Request {#RamdiskController.Create_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>block_size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>block_count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>type_guid</code></td>
            <td>
                <code><a class='link' href='#GUID'>GUID</a>?</code>
            </td>
        </tr></table>


#### Response {#RamdiskController.Create_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>

### CreateFromVmo {#RamdiskController.CreateFromVmo}

<p>Initializes a new Ramdisk instance from a VMO. Uses a block size of <code>PAGE_SIZE</code>,
and derives the block count from the size of the VMO.</p>


#### Request {#RamdiskController.CreateFromVmo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response {#RamdiskController.CreateFromVmo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>

### CreateFromVmoWithBlockSize {#RamdiskController.CreateFromVmoWithBlockSize}



#### Request {#RamdiskController.CreateFromVmoWithBlockSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>block_size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#RamdiskController.CreateFromVmoWithBlockSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>



## **STRUCTS**

### BlockWriteCounts  {#BlockWriteCounts data-text="BlockWriteCounts"}
*Defined in [fuchsia.hardware.ramdisk/ramdisk.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ramdisk/ramdisk.fidl;l=25)*

<p>Counters for the number of write requests since the last call to either
&quot;SleepAfter&quot; or &quot;Wake&quot;. All units are in individual blocks.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BlockWriteCounts.received">
            <td><code>received</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BlockWriteCounts.successful">
            <td><code>successful</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BlockWriteCounts.failed">
            <td><code>failed</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### GUID  {#GUID data-text="GUID"}
*Defined in [fuchsia.hardware.ramdisk/ramdisk.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ramdisk/ramdisk.fidl;l=84)*

<p>An array of bytes interpreted as a GUID. Wrapped in a struct to
allow optional GUIDs.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="GUID.value">
            <td><code>value</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="GUID_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ramdisk/ramdisk.fidl;l=79">GUID_LEN</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Matches the value of ZBI_PARTITION_GUID_LEN.</p>

</td>
        </tr>
    <tr id="MAX_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ramdisk/ramdisk.fidl;l=88">MAX_NAME_LENGTH</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="RAMDISK_FLAG_DISCARD_NOT_FLUSHED_ON_WAKE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ramdisk/ramdisk.fidl;l=15">RAMDISK_FLAG_DISCARD_NOT_FLUSHED_ON_WAKE</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="RAMDISK_FLAG_DISCARD_RANDOM">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ramdisk/ramdisk.fidl;l=20">RAMDISK_FLAG_DISCARD_RANDOM</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="RAMDISK_FLAG_RESUME_ON_WAKE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ramdisk/ramdisk.fidl;l=11">RAMDISK_FLAG_RESUME_ON_WAKE</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Identifies if requests which are sent ot the ramdisk while it is
considered &quot;asleep&quot; should be processed when the ramdisk wakes up.
If this flag is not set, those requests are failed immediately.</p>

</td>
        </tr>
    
</table>



