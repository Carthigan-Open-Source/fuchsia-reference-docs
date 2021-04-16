[TOC]

# fuchsia.hardware.serialimpl


## **PROTOCOLS**

## SerialImpl {#SerialImpl}
*Defined in [fuchsia.hardware.serialimpl/serial-impl.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.serialimpl/serial-impl.banjo;l=25)*


### Config {#fuchsia.hardware.serialimpl/SerialImpl.Config}

<p>Configures the given serial port.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Enable {#fuchsia.hardware.serialimpl/SerialImpl.Enable}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enable</code></td>
            <td>
                <code>bool</code>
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

### GetInfo {#fuchsia.hardware.serialimpl/SerialImpl.GetInfo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### Read {#fuchsia.hardware.serialimpl/SerialImpl.Read}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### SetNotifyCallback {#fuchsia.hardware.serialimpl/SerialImpl.SetNotifyCallback}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cb</code></td>
            <td>
                <code><a class='link' href='#SerialNotify'>SerialNotify</a></code>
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

### Write {#fuchsia.hardware.serialimpl/SerialImpl.Write}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buf</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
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
            <td><code>actual</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

## SerialNotify {#SerialNotify}
*Defined in [fuchsia.hardware.serialimpl/serial-impl.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.serialimpl/serial-impl.banjo;l=20)*

<p>Callback for notification of readable/writeable state changes
This may be called from an interrupt thread it should just signal another thread
and return as soon as possible. In particular, it may not be safe to make protocol calls
from these callbacks.</p>

### Callback {#fuchsia.hardware.serialimpl/SerialNotify.Callback}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#SerialState'>SerialState</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**



## **ENUMS**

### SerialState {#SerialState}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.serialimpl/serial-impl.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.serialimpl/serial-impl.banjo;l=10)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SerialState.READABLE">
            <td><code>READABLE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="SerialState.WRITABLE">
            <td><code>WRITABLE</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>











