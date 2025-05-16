<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.uwb

<p>APIs for interacting with Ultra-Wideband vendor drivers.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Snoop {#Snoop}
*Defined in [fuchsia.hardware.uwb/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.uwb/vendor.fidl;l=48)*
<p>The Snoop protocol is an output-only channel for monitoring UCI traffic. The
snoop channel contains messages that are sent from the Host to the
Controller (e.g. control packets, data packets). The snoop channel also
contains responses sent from the Controller to the Host (e.g. response
packets, notification packets, data packets).</p>


### WatchPacket {#Snoop.WatchPacket}

<p>A hanging-get method that returns when packets have been transmitted or
received. The server is allowed to drop packets if the client takes too
long to call WatchPacket().</p>



#### Request {#Snoop.WatchPacket_Request}

&lt;EMPTY&gt;


#### Response {#Snoop.WatchPacket_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Snoop_WatchPacket_Result'>Snoop_WatchPacket_Result</a></code>
            </td>
        </tr>
</table>

## Uci {#Uci}
*Defined in [fuchsia.hardware.uwb/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.uwb/vendor.fidl;l=68)*
<p>The UCI protocol is the way the UWB HAL interfaces with the vendor chip via
the Driver.</p>


### Send {#Uci.Send}

<p>Send serialized UCI packets to the UWB Controller via the Driver. The
UWB HAL or driver aren't responsible for performing any packet
segmentation or reassembly. Bytes will be sent to the UWB Controller as
is.</p>
<p>NOTE: The UWB spec requires the host to wait for a response to a sent
command before sending another (FiRa UWB UCI Generic Specification
Version 3.0.0 Section 4.3.1). This method can be called multiple times
to queue up data to be sent to the UWB Controller (e.g. when sending a
segmented packet). However, it's the Host's responsibility to ensure
only a single command is sent.</p>



#### Request {#Uci.Send_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UciSendRequest'>UciSendRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Uci.Send_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Uci_Send_Result'>Uci_Send_Result</a></code>
            </td>
        </tr>
</table>

### SessionInit {#Uci.SessionInit}

<p>Perform vendor specific session initialization for a given session id.</p>
<p>Session initialization is done via the Session Init UCI command
(FiRa UWB UCI Generic Specification Version 3.0.0 Section 7.2.1). This
command is normally sent by the upper layers of the stack via Send(...).
However, some Controllers may require vendor specific configuration
during session initialization. This command instructs the Driver to
perform that vendor specific initialization, inserting the necessary
bytes into the UCI data stream.</p>



#### Request {#Uci.SessionInit_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UciSessionInitRequest'>UciSessionInitRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Uci.SessionInit_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Uci_SessionInit_Result'>Uci_SessionInit_Result</a></code>
            </td>
        </tr>
</table>

### WatchReceive {#Uci.WatchReceive}

<p>Watch for UCI packets from the UWB Controller. The UWB HAL or driver
isn't responsible for performing any packet segmentation or
reassembly. Bytes will be sent to the UWB Host as is.</p>



#### Request {#Uci.WatchReceive_Request}

&lt;EMPTY&gt;


#### Response {#Uci.WatchReceive_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Uci_WatchReceive_Result'>Uci_WatchReceive_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Uci_Send_Response  {#Uci_Send_Response data-text="Uci_Send_Response"}
*Defined in [fuchsia.hardware.uwb/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.uwb/vendor.fidl;l=82)*

&lt;EMPTY&gt;

### Uci_SessionInit_Response  {#Uci_SessionInit_Response data-text="Uci_SessionInit_Response"}
*Defined in [fuchsia.hardware.uwb/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.uwb/vendor.fidl;l=95)*

&lt;EMPTY&gt;



## **TABLES**

### Packet  {#Packet data-text="Packet"}


*Defined in [fuchsia.hardware.uwb/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.uwb/vendor.fidl;l=23)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Packet.data">
<td><h3 id="Packet.data" class="add-link hide-from-toc">1</h3></td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;:65540</code>
            </td>
            <td></td>
        </tr>
</table>

### Snoop_WatchPacket_Response  {#Snoop_WatchPacket_Response data-text="Snoop_WatchPacket_Response"}


*Defined in [fuchsia.hardware.uwb/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.uwb/vendor.fidl;l=52)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Snoop_WatchPacket_Response.packets">
<td><h3 id="Snoop_WatchPacket_Response.packets" class="add-link hide-from-toc">1</h3></td>
            <td><code>packets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SnoopPacket'>SnoopPacket</a>&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="Snoop_WatchPacket_Response.dropped_sent">
<td><h3 id="Snoop_WatchPacket_Response.dropped_sent" class="add-link hide-from-toc">2</h3></td>
            <td><code>dropped_sent</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of outbound packets dropped since the last response to
WatchPacket(). These packets are excluded from <code>packets</code>. This is
only non-zero when WatchPacket() is slow to poll.</p>
</td>
        </tr>
        <tr id="Snoop_WatchPacket_Response.dropped_received">
<td><h3 id="Snoop_WatchPacket_Response.dropped_received" class="add-link hide-from-toc">3</h3></td>
            <td><code>dropped_received</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of inbound packets dropped since the last response to
WatchPacket(). These packets are excluded from <code>packets</code>. This is
only non-zero when WatchPacket() is slow to poll.</p>
</td>
        </tr>
</table>

### UciSendRequest  {#UciSendRequest data-text="UciSendRequest"}


*Defined in [fuchsia.hardware.uwb/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.uwb/vendor.fidl;l=80)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="UciSendRequest.packets">
<td><h3 id="UciSendRequest.packets" class="add-link hide-from-toc">1</h3></td>
            <td><code>packets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Packet'>Packet</a>&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### UciSessionInitRequest  {#UciSessionInitRequest data-text="UciSessionInitRequest"}


*Defined in [fuchsia.hardware.uwb/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.uwb/vendor.fidl;l=93)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="UciSessionInitRequest.session_id">
<td><h3 id="UciSessionInitRequest.session_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>session_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
</table>

### Uci_WatchReceive_Response  {#Uci_WatchReceive_Response data-text="Uci_WatchReceive_Response"}


*Defined in [fuchsia.hardware.uwb/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.uwb/vendor.fidl;l=100)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Uci_WatchReceive_Response.packets">
<td><h3 id="Uci_WatchReceive_Response.packets" class="add-link hide-from-toc">1</h3></td>
            <td><code>packets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Packet'>Packet</a>&gt;</code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### SnoopPacket [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SnoopPacket data-text="SnoopPacket"}
*Defined in [fuchsia.hardware.uwb/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.uwb/vendor.fidl;l=34)*
<p>The full packet sent between the controller and the host, including
packet headers.</p>
<p>Note: if the host or controller performed packet segmentation, the bytes
represented here won't be reassembled and will be in segmented form. See
FiRa UWB UCI Generic Specification Version 3.0.0 Section 4.4 for more
information on segmentation and reassembly.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SnoopPacket.to_controller_data">
<td><h3 id="SnoopPacket.to_controller_data" class="add-link hide-from-toc">1</h3></td>
            <td><code>to_controller_data</code></td>
            <td>
                <code><a class='link' href='#Packet'>Packet</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SnoopPacket.from_controller_data">
<td><h3 id="SnoopPacket.from_controller_data" class="add-link hide-from-toc">2</h3></td>
            <td><code>from_controller_data</code></td>
            <td>
                <code><a class='link' href='#Packet'>Packet</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SnoopPacket.command">
<td><h3 id="SnoopPacket.command" class="add-link hide-from-toc">3</h3></td>
            <td><code>command</code></td>
            <td>
                <code><a class='link' href='#Packet'>Packet</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SnoopPacket.response">
<td><h3 id="SnoopPacket.response" class="add-link hide-from-toc">4</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Packet'>Packet</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SnoopPacket.notification">
<td><h3 id="SnoopPacket.notification" class="add-link hide-from-toc">5</h3></td>
            <td><code>notification</code></td>
            <td>
                <code><a class='link' href='#Packet'>Packet</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Snoop_WatchPacket_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Snoop_WatchPacket_Result data-text="Snoop_WatchPacket_Result"}
*Defined in [fuchsia.hardware.uwb/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.uwb/vendor.fidl;l=52)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Snoop_WatchPacket_Result.response">
<td><h3 id="Snoop_WatchPacket_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Snoop_WatchPacket_Response'>Snoop_WatchPacket_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Snoop_WatchPacket_Result.framework_err">
<td><h3 id="Snoop_WatchPacket_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Uci_Send_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Uci_Send_Result data-text="Uci_Send_Result"}
*Defined in [fuchsia.hardware.uwb/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.uwb/vendor.fidl;l=82)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Uci_Send_Result.response">
<td><h3 id="Uci_Send_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Uci_Send_Response'>Uci_Send_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Uci_Send_Result.framework_err">
<td><h3 id="Uci_Send_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Uci_SessionInit_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Uci_SessionInit_Result data-text="Uci_SessionInit_Result"}
*Defined in [fuchsia.hardware.uwb/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.uwb/vendor.fidl;l=95)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Uci_SessionInit_Result.response">
<td><h3 id="Uci_SessionInit_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Uci_SessionInit_Response'>Uci_SessionInit_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Uci_SessionInit_Result.framework_err">
<td><h3 id="Uci_SessionInit_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Uci_WatchReceive_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Uci_WatchReceive_Result data-text="Uci_WatchReceive_Result"}
*Defined in [fuchsia.hardware.uwb/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.uwb/vendor.fidl;l=100)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Uci_WatchReceive_Result.response">
<td><h3 id="Uci_WatchReceive_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Uci_WatchReceive_Response'>Uci_WatchReceive_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Uci_WatchReceive_Result.framework_err">
<td><h3 id="Uci_WatchReceive_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_PACKET_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.uwb/vendor.fidl;l=21">MAX_PACKET_SIZE</a></td>
                <td>
                    <code>65540</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### Vendor {#Vendor data-text="Vendor"}

*Defined in [fuchsia.hardware.uwb/vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.uwb/vendor.fidl;l=107)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="uci">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.uwb/vendor.fidl;l=108">uci</a></td>
            <td>
                <code>fuchsia.hardware.uwb/Uci</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="snoop">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.uwb/vendor.fidl;l=109">snoop</a></td>
            <td>
                <code>fuchsia.hardware.uwb/Snoop</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
