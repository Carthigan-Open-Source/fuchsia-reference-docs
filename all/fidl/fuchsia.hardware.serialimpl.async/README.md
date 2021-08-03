<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.serialimpl.async



## **PROTOCOLS**

## SerialImplAsync {#SerialImplAsync}
*Defined in [fuchsia.hardware.serialimpl.async/serial-impl-async.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.serialimpl.async/serial-impl-async.fidl;l=16)*



### CancelAll {#SerialImplAsync.CancelAll}

<p>Immediately cancels all outstanding asynchronous I/O</p>


#### Request {#SerialImplAsync.CancelAll_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#SerialImplAsync.CancelAll_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Config {#SerialImplAsync.Config}

<p>Configures the given serial port.</p>


#### Request {#SerialImplAsync.Config_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>baud_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#SerialImplAsync.Config_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Enable {#SerialImplAsync.Enable}



#### Request {#SerialImplAsync.Enable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enable</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#SerialImplAsync.Enable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetInfo {#SerialImplAsync.GetInfo}



#### Request {#SerialImplAsync.GetInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#SerialImplAsync.GetInfo_Response}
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
                <code><a class='link' href='../fuchsia.hardware.serial/'>fuchsia.hardware.serial</a>/<a class='link' href='../fuchsia.hardware.serial/#SerialPortInfo'>SerialPortInfo</a></code>
            </td>
        </tr></table>

### ReadAsync {#SerialImplAsync.ReadAsync}

<p>Queues a receive operation. It is an error to queue
more than one receive operation at a time.
The callback will be invoked on the interrupt thread or the calling thread
if the write completes immediately.
ZX_ERR_NOT_SUPPORTED will be returned if a read is already pending.</p>


#### Request {#SerialImplAsync.ReadAsync_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#SerialImplAsync.ReadAsync_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>buf</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>

### WriteAsync {#SerialImplAsync.WriteAsync}

<p>Queues a packet for transmission. It is an error to queue
more than one transmit at a time. The callback will be invoked
on the interrupt thread, or the calling thread if data is available.
ZX_ERR_NOT_SUPPORTED will be returned if a write is already pending.</p>


#### Request {#SerialImplAsync.WriteAsync_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buf</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response {#SerialImplAsync.WriteAsync_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**



## **ENUMS**

### SerialState [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SerialState}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.serialimpl.async/serial-impl-async.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.serialimpl.async/serial-impl-async.fidl;l=9)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SerialState.READABLE">
            <td><code>READABLE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="SerialState.WRITABLE">
            <td><code>WRITABLE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>











