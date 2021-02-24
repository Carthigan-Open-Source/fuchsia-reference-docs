[TOC]

# fuchsia.hardware.bluetooth


## **PROTOCOLS**

## Emulator {#Emulator}
*Defined in [fuchsia.hardware.bluetooth/emulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.bluetooth/emulator.fidl;l=12)*

<p>Represents the bt-emulator device protocol. A bt-emulator device is used for configuring and
publishing fake bt-hci devices.</p>

### Open {#fuchsia.hardware.bluetooth/Emulator.Open}

<p>Opens a fake controller management channel that speaks the
&quot;//sdk/fidl/fuchsia.bluetooth.test.HciEmulator&quot; protocol.
Only one channel to this protocol can be open on a given bt-hci-emulator
device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



## Hci {#Hci}
*Defined in [fuchsia.hardware.bluetooth/hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.bluetooth/hci.fidl;l=10)*


### OpenAclDataChannel {#fuchsia.hardware.bluetooth/Hci.OpenAclDataChannel}

<p>Opens a acl data channel on the provided handle. The zircon channel is
closed in the event of an error opening the hci channel or if the hci
channel is already associated with a handle to another zircon channel.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### OpenCommandChannel {#fuchsia.hardware.bluetooth/Hci.OpenCommandChannel}

<p>Opens a command/event channel on the provided handle. The zircon channel
is closed in the event of an error opening the hci channel or if the hci
channel is already associated with a handle to another zircon channel.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### OpenSnoopChannel {#fuchsia.hardware.bluetooth/Hci.OpenSnoopChannel}

<p>Opens a snoop channel on the provided handle. The zircon channel is
closed in the event of an error opening the hci channel or if the hci
channel is already associated with a handle to another zircon channel.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



## Host {#Host}
*Defined in [fuchsia.hardware.bluetooth/host.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.bluetooth/host.fidl;l=10)*


### Open {#fuchsia.hardware.bluetooth/Host.Open}

<p>Connects to the host driver on the provided handle. The zircon channel
is closed in the event of an error connecting to the driver. This
channel speaks the &quot;/src/connectivity/bluetooth/fidl/fuchsia.bluetooth.host.Host&quot;
protocol.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**













