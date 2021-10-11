<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.bluetooth



## **PROTOCOLS**

## Emulator {#Emulator}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=21)*

<p>Represents the bt-emulator device protocol. A bt-emulator device is used for configuring and
publishing fake bt-hci devices.</p>


### Open {#Emulator.Open}

<p>Opens a fake controller management channel that speaks the
&quot;//sdk/fidl/fuchsia.bluetooth.test.HciEmulator&quot; protocol.
Only one channel to this protocol can be open on a given bt-hci-emulator
device.</p>


#### Request {#Emulator.Open_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



## EmulatorController {#EmulatorController}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=11)*

<p>Used for spawning bluetooth emulator devices.</p>


### Create {#EmulatorController.Create}

<p>Creates a child device, and returns the name of the child created.</p>


#### Request {#EmulatorController.Create_Request}
&lt;EMPTY&gt;


#### Response {#EmulatorController.Create_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#EmulatorController_Create_Result'>EmulatorController_Create_Result</a></code>
            </td>
        </tr></table>

## Hci {#Hci}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=9)*



### OpenAclDataChannel {#Hci.OpenAclDataChannel}

<p>Opens a acl data channel on the provided handle. The zircon channel is
closed in the event of an error opening the hci channel or if the hci
channel is already associated with a handle to another zircon channel.</p>


#### Request {#Hci.OpenAclDataChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### OpenCommandChannel {#Hci.OpenCommandChannel}

<p>Opens a command/event channel on the provided handle. The zircon channel
is closed in the event of an error opening the hci channel or if the hci
channel is already associated with a handle to another zircon channel.</p>


#### Request {#Hci.OpenCommandChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### OpenSnoopChannel {#Hci.OpenSnoopChannel}

<p>Opens a snoop channel on the provided handle. The zircon channel is
closed in the event of an error opening the hci channel or if the hci
channel is already associated with a handle to another zircon channel.</p>


#### Request {#Hci.OpenSnoopChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



## Host {#Host}
*Defined in [fuchsia.hardware.bluetooth/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/host.fidl;l=9)*



### Open {#Host.Open}

<p>Connects to the host driver on the provided handle. The zircon channel
is closed in the event of an error connecting to the driver. This
channel speaks the &quot;/src/connectivity/bluetooth/fidl/fuchsia.bluetooth.host.Host&quot;
protocol.</p>


#### Request {#Host.Open_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**

### EmulatorController_Create_Response  {#EmulatorController_Create_Response data-text="EmulatorController_Create_Response"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=13)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EmulatorController_Create_Response.name">
            <td><code>name</code></td>
            <td>
                <code>string[32]?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### EmulatorController_Create_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#EmulatorController_Create_Result data-text="EmulatorController_Create_Result"}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=13)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="EmulatorController_Create_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#EmulatorController_Create_Response'>EmulatorController_Create_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="EmulatorController_Create_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=8">MAX_NAME_LENGTH</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



