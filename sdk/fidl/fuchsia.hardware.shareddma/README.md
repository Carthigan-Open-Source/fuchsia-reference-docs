[TOC]

# fuchsia.hardware.shareddma


## **PROTOCOLS**

## DmaNotifyCallback {#DmaNotifyCallback}
*Defined in [fuchsia.hardware.shareddma/shareddma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.shareddma/shareddma.fidl;l=19)*


### Callback {#fuchsia.hardware.shareddma/DmaNotifyCallback.Callback}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#DmaState'>DmaState</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## SharedDma {#SharedDma}
*Defined in [fuchsia.hardware.shareddma/shareddma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.shareddma/shareddma.fidl;l=24)*


### GetBufferPosition {#fuchsia.hardware.shareddma/SharedDma.GetBufferPosition}

<p>Returns the current position within memory where is the DMA has written to or read from.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>position</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetTransferSize {#fuchsia.hardware.shareddma/SharedDma.GetTransferSize}

<p>It must always be assumed that the DMA is in the process of transfering this amount
of data (accounting for warp around) into or from memory, hence for:
Device to memory DMAs, it is not safe to read this amount past the buffer position.
Memory to device DMAs, it is not safe to write this amount before the buffer position.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>available_size</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### InitializeAndGetBuffer {#fuchsia.hardware.shareddma/SharedDma.InitializeAndGetBuffer}

<p>Initializes and provides a VMO for memory source or destination.
Only supports device to memory and memory to device DMAs.
The provided id is opaque and HW specific.  The id implicitly defines the direction of the
DMA (biderectional DMAs are not supported yet).  Transfer sizes and alignment are
managed within the shared DMA driver.</p>

#### Request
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


#### Response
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

### SetNotifyCallback {#fuchsia.hardware.shareddma/SharedDma.SetNotifyCallback}

<p>Specifies a callback for notifications of state change.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Start {#fuchsia.hardware.shareddma/SharedDma.Start}

<p>Start DMA</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### Stop {#fuchsia.hardware.shareddma/SharedDma.Stop}

<p>Stop DMA</p>

#### Request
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

### DmaState {#DmaState}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.shareddma/shareddma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.shareddma/shareddma.fidl;l=13)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DmaState.COMPLETED">
            <td><code>COMPLETED</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="DmaState.FAILED">
            <td><code>FAILED</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### DmaType {#DmaType}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.shareddma/shareddma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.shareddma/shareddma.fidl;l=8)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DmaType.REGULAR">
            <td><code>REGULAR</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="DmaType.CYCLIC">
            <td><code>CYCLIC</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>











