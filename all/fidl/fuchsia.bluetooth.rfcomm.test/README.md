<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.bluetooth.rfcomm.test



## **PROTOCOLS**

## RfcommTest {#RfcommTest}
*Defined in [fuchsia.bluetooth.rfcomm.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.rfcomm.test/test.fidl;l=22)*

<p>Provides additional methods to initiate RFCOMM protocol behavior. These methods
are strictly for testing.</p>


### Disconnect {#RfcommTest.Disconnect}

<p>Disconnect the RFCOMM session with the connected peer.</p>
<p>This is a no-op if there is no connected peer with identifier <code>id</code>.</p>
<ul>
<li>request <code>id</code> is the unique identifier associated with the connected RFCOMM peer.</li>
</ul>


#### Request {#RfcommTest.Disconnect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr></table>



### RemoteLineStatus {#RfcommTest.RemoteLineStatus}

<p>Notify the connected peer of a change in the remote line status.</p>
<p>This is a no-op if there is no connected peer with identifier <code>id</code>.</p>
<ul>
<li>request <code>id</code> is the unique identifier associated with the connected RFCOMM peer.</li>
<li>request <code>channel_number</code> is the identifier of the RFCOMM channel whose line status changed.</li>
<li>request <code>status</code> is the status of the line.</li>
</ul>


#### Request {#RfcommTest.RemoteLineStatus_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr><tr>
            <td><code>channel_number</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.bredr/'>fuchsia.bluetooth.bredr</a>/<a class='link' href='../fuchsia.bluetooth.bredr/#RfcommChannel'>RfcommChannel</a></code>
            </td>
        </tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>





## **STRUCTS**



## **ENUMS**

### Status [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Status}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.rfcomm.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.rfcomm.test/test.fidl;l=12)*

<p>The status of the line.</p>
<p>These are defined in GSM 07.10 Section 5.4.6.3.10.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Status.OK">
            <td><code>OK</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="Status.OVERRUN_ERROR">
            <td><code>OVERRUN_ERROR</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Status.PARITY_ERROR">
            <td><code>PARITY_ERROR</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="Status.FRAMING_ERROR">
            <td><code>FRAMING_ERROR</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>











