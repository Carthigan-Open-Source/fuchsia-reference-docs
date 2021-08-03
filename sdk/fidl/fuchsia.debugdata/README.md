<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.debugdata



## **PROTOCOLS**

## DebugData {#DebugData}
*Defined in [fuchsia.debugdata/debugdata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugdata/debugdata.fidl;l=16)*

<p>DebugData defines the interface for instrumentation configuration and data
publishing.</p>


### LoadConfig {#DebugData.LoadConfig}

<p>The program runtime names a <code>config_name</code> referring to a debug
configuration of some kind and gets back a VMO to read configuration
data from.  The sanitizer runtimes use this to allow large options
text to be stored in a file rather than passed directly in environment
strings.</p>


#### Request {#DebugData.LoadConfig_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config_name</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>


#### Response {#DebugData.LoadConfig_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
        </tr></table>

### Publish {#DebugData.Publish}

<p>The program runtime sends a string naming a <code>data_sink</code> and transfers
the sole handle to a VMO containing the <code>data</code> it wants published
there.  The <code>data_sink</code> string identifies a type of data, and the
VMO's object name can specifically identify the data set in this VMO.
The ZX_PROP_VMO_CONTENT_SIZE property should be set on the VMO to
indicate the precise size of the data in case that is not whole pages;
however, leaving it unset (i.e. 0) is acceptable when the whole-page
size of the VMO is the intended size of dump.  The client must
transfer the only handle to the VMO (which prevents the VMO being
resized without the receiver's knowledge), but it might still have the
VMO mapped in and continue to write data to it.  Code instrumentation
runtimes use this to deliver large binary trace results. In such cases,
the client should use the <code>vmo_token</code> channel to signal when the VMO
is ready for processing by the recipient.  The receiver will not
process the VMO until the <code>vmo_token</code> channel is closed. Therefore,
the client should retain the <code>vmo_token</code> channel until it has
completed all writes to the VMO.</p>


#### Request {#DebugData.Publish_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data_sink</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>vmo_token</code></td>
            <td>
                <code>request&lt;<a class='link' href='#DebugDataVmoToken'>DebugDataVmoToken</a>&gt;</code>
            </td>
        </tr></table>



## DebugDataVmoToken {#DebugDataVmoToken}
*Defined in [fuchsia.debugdata/debugdata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugdata/debugdata.fidl;l=55)*

<p>DebugDataVmoToken is an empty protocol used by a client calling
<code>DebugData.Publish</code> to indicate when the reciever may begin processing a
VMO. See <code>DebugData.Publish</code> for more details.</p>




## **STRUCTS**











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugdata/debugdata.fidl;l=10">MAX_NAME</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum length, in bytes, of data sink or configuration name.
TODO(mcgrathr): Align this with file name limits in some fs protocol.</p>

</td>
        </tr>
    
</table>



