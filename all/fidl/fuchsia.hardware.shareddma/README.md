<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.shareddma



## **PROTOCOLS**

## DmaNotifyCallback {#DmaNotifyCallback}
*Defined in [fuchsia.hardware.shareddma/shareddma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.shareddma/shareddma.fidl;l=19)*



### Callback {#DmaNotifyCallback.Callback}



#### Request {#DmaNotifyCallback.Callback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#DmaState'>DmaState</a></code>
            </td>
        </tr></table>


#### Response {#DmaNotifyCallback.Callback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## SharedDma {#SharedDma}
*Defined in [fuchsia.hardware.shareddma/shareddma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.shareddma/shareddma.fidl;l=27)*



### GetBufferPosition {#SharedDma.GetBufferPosition}

<p>Returns the current position within memory where is the DMA has written to or read from.</p>


#### Request {#SharedDma.GetBufferPosition_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#SharedDma.GetBufferPosition_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>position</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetTransferSize {#SharedDma.GetTransferSize}

<p>It must always be assumed that the DMA is in the process of transfering this amount
of data (accounting for warp around) into or from memory, hence for:
Device to memory DMAs, it is not safe to read this amount past the buffer position.
Memory to device DMAs, it is not safe to write this amount before the buffer position.</p>


#### Request {#SharedDma.GetTransferSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#SharedDma.GetTransferSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>available_size</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### InitializeAndGetBuffer {#SharedDma.InitializeAndGetBuffer}

<p>Initializes and provides a VMO for memory source or destination.
Only supports device to memory and memory to device DMAs.
The provided id is opaque and HW specific.  The id implicitly defines the direction of the
DMA (biderectional DMAs are not supported yet).  Transfer sizes and alignment are
managed within the shared DMA driver.</p>


#### Request {#SharedDma.InitializeAndGetBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#DmaType'>DmaType</a></code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#SharedDma.InitializeAndGetBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>

### SetNotifyCallback {#SharedDma.SetNotifyCallback}

<p>Specifies a callback for notifications of state change.</p>


#### Request {#SharedDma.SetNotifyCallback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>cb</code></td>
            <td>
                <code><a class='link' href='#DmaNotifyCallback'>DmaNotifyCallback</a></code>
            </td>
        </tr></table>


#### Response {#SharedDma.SetNotifyCallback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Start {#SharedDma.Start}

<p>Start DMA</p>


#### Request {#SharedDma.Start_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### Stop {#SharedDma.Stop}

<p>Stop DMA</p>


#### Request {#SharedDma.Stop_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>





## **STRUCTS**



## **ENUMS**

### DmaState [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#DmaState}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.shareddma/shareddma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.shareddma/shareddma.fidl;l=12)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DmaState.COMPLETED">
            <td><code>COMPLETED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="DmaState.FAILED">
            <td><code>FAILED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### DmaType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#DmaType}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.shareddma/shareddma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.shareddma/shareddma.fidl;l=7)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DmaType.REGULAR">
            <td><code>REGULAR</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="DmaType.CYCLIC">
            <td><code>CYCLIC</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>











