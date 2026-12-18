<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.bluetooth

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## Channel {#Channel}
*Defined in [fuchsia.bluetooth/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/channel.fidl;l=20)*
<p>A duplex channel for sending/recieving <a class='link' href='#Packet'>Packet</a>s. This protocol also
serves as a token to keeping the <code>Channel</code> open. Closing this protocol (and
the associated <code>socket</code> for BR/EDR channels) will close the underlying
channel.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 23</span></div>


### Receive {#Channel.Receive}

<p>Hanging get that waits for inbound packets. Only one <code>Receive</code>
may be pending at a time.</p>



#### Request {#Channel.Receive_Request}

&lt;EMPTY&gt;


#### Response {#Channel.Receive_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Channel_Receive_Result'>Channel_Receive_Result</a></code>
            </td>
        </tr>
</table>

### Send {#Channel.Send}

<p>Send multiple packets of data over the channel. Only one <code>Send</code>
may be pending at a time.</p>



#### Request {#Channel.Send_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>packets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Packet'>Packet</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Channel.Send_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Channel_Send_Result'>Channel_Send_Result</a></code>
            </td>
        </tr>
</table>

### WatchChannelParameters {#Channel.WatchChannelParameters}

<p>For RFCOMM channels, this will not return and calls will hang
indefinitely.</p>
<p>For BR/EDR L2CAP connection-oriented channels this will currently not
return and calls will hang indefinitely. The initial channel parameters
are provided in <a class='link' href='../fuchsia.bluetooth.bredr/'>fuchsia.bluetooth.bredr</a>/<a class='link' href='../fuchsia.bluetooth.bredr/#Channel'>Channel</a>.</p>
<p>For LE L2CAP connection-oriented channels, the first call will
immediately return the parameters of the remote side of the channel.
Subsequent calls will hang until the <a class='link' href='#ChannelParameters'>ChannelParameters</a> change, at
which point it will return the new parameters, including those that have
not changed.</p>



#### Request {#Channel.WatchChannelParameters_Request}

&lt;EMPTY&gt;


#### Response {#Channel.WatchChannelParameters_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Channel_WatchChannelParameters_Result'>Channel_WatchChannelParameters_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Address  {#Address data-text="Address"}
*Defined in [fuchsia.bluetooth/address.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/address.fidl;l=16)*
<p>Represents a 48-bit Bluetooth Device Address.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Address.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#AddressType'>AddressType</a></code>
            </td>
            <td><p>Type of the device address.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Address.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;6&gt;</code>
            </td>
            <td><p>The device address bytes in little-endian order.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Bool  {#Bool data-text="Bool"}
*Defined in [fuchsia.bluetooth/deprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/deprecated.fidl;l=10)*
<p><b>DEPRECATED </b></p>
<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Bool.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Channel_Receive_Response  {#Channel_Receive_Response data-text="Channel_Receive_Response"}
*Defined in [fuchsia.bluetooth/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/channel.fidl;l=29)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Channel_Receive_Response.packets">
            <td><code>packets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Packet'>Packet</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Channel_Send_Response  {#Channel_Send_Response data-text="Channel_Send_Response"}
*Defined in [fuchsia.bluetooth/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/channel.fidl;l=25)*

&lt;EMPTY&gt;

### DeviceClass  {#DeviceClass data-text="DeviceClass"}
*Defined in [fuchsia.bluetooth/device_class.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=13)*
<p>The "Class of Device/Service" is a variable-format field that defines the category of a
Bluetooth device. The bitfield is divided into segments called "major service class",
"major device class", and "minor device class".</p>
<p>No assumptions about the specific functionality or characteristics of any application should be
based solely on its inclusion within a Major or Minor device class. For more information, see
https://www.bluetooth.com/specifications/assigned-numbers/baseband.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DeviceClass.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Error  {#Error data-text="Error"}
*Defined in [fuchsia.bluetooth/deprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/deprecated.fidl;l=43)*
<p><b>DEPRECATED </b>- Use protocol specific error enums instead</p>
<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Error.error_code">
            <td><code>error_code</code></td>
            <td>
                <code><a class='link' href='#ErrorCode'>ErrorCode</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Error.protocol_error_code">
            <td><code>protocol_error_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Error.description">
            <td><code>description</code></td>
            <td>
                <code>string?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HostId  {#HostId data-text="HostId"}
*Defined in [fuchsia.bluetooth/id.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/id.fidl;l=7)*
<p>64-bit unique value used by the system to identify host adapters.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="HostId.value">
            <td><code>value</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Int8  {#Int8 data-text="Int8"}
*Defined in [fuchsia.bluetooth/deprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/deprecated.fidl;l=15)*
<p><b>DEPRECATED </b></p>
<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Int8.value">
            <td><code>value</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Packet  {#Packet data-text="Packet"}
*Defined in [fuchsia.bluetooth/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/channel.fidl;l=11)*
<p>A payload of data sourced from or sent to a protocol or service on the
remote peer.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 23</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Packet.packet">
            <td><code>packet</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PeerId  {#PeerId data-text="PeerId"}
*Defined in [fuchsia.bluetooth/id.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/id.fidl;l=12)*
<p>64-bit unique value used by the system to identify peer devices.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PeerId.value">
            <td><code>value</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Status  {#Status data-text="Status"}
*Defined in [fuchsia.bluetooth/deprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/deprecated.fidl;l=61)*
<p><b>DEPRECATED </b>- Use protocol specific error enums and the &#x27;error&#x27; syntax instead</p>
<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Status.error">
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UInt16  {#UInt16 data-text="UInt16"}
*Defined in [fuchsia.bluetooth/deprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/deprecated.fidl;l=20)*
<p><b>DEPRECATED </b></p>
<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="UInt16.value">
            <td><code>value</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Uuid  {#Uuid data-text="Uuid"}
*Defined in [fuchsia.bluetooth/uuid.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/uuid.fidl;l=9)*
<p>Represents a Bluetooth UUID in its 128-bit canonical form. While the Bluetooth standard supports
16- and 32-bit short form UUIDs over the wire, the Fuchsia FIDL libraries require all UUIDs to
be represented in their canonical 128-bit form.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Uuid.value">
            <td><code>value</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;16&gt;</code>
            </td>
            <td><p>The UUID bytes in little-endian order.</p>
</td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### AddressType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AddressType data-text="AddressType"}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth/address.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/address.fidl;l=7)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AddressType.PUBLIC">
<td><h3 id="AddressType.PUBLIC" class="add-link hide-from-toc">PUBLIC</h3></td>
            <td><code>1</code></td>
            <td><p>LE public device address or <code>BR/EDR</code> <code>BD_ADDR</code>.</p>
</td>
        </tr>
        <tr id="AddressType.RANDOM">
<td><h3 id="AddressType.RANDOM" class="add-link hide-from-toc">RANDOM</h3></td>
            <td><code>2</code></td>
            <td><p>LE private or static random device address.</p>
</td>
        </tr>
</table>

### Appearance [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Appearance data-text="Appearance"}
Type: <code>uint16</code>

*Defined in [fuchsia.bluetooth/appearance.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/appearance.fidl;l=12)*
<p>Possible values for the LE Appearance property which describes the external
appearance of a peer at a high level.
(See the Bluetooth assigned-numbers document:
https://www.bluetooth.com/specifications/gatt/viewer?attributeXmlFile=org.bluetooth.characteristic.gap.appearance.xml)
This enum is flexible as newer devices may use new appearance values and in the future the
assigned numbers document may have additional entries.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Appearance.UNKNOWN">
<td><h3 id="Appearance.UNKNOWN" class="add-link hide-from-toc">UNKNOWN</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.PHONE">
<td><h3 id="Appearance.PHONE" class="add-link hide-from-toc">PHONE</h3></td>
            <td><code>64</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.COMPUTER">
<td><h3 id="Appearance.COMPUTER" class="add-link hide-from-toc">COMPUTER</h3></td>
            <td><code>128</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.WATCH">
<td><h3 id="Appearance.WATCH" class="add-link hide-from-toc">WATCH</h3></td>
            <td><code>192</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.WATCH_SPORTS">
<td><h3 id="Appearance.WATCH_SPORTS" class="add-link hide-from-toc">WATCH_SPORTS</h3></td>
            <td><code>193</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.CLOCK">
<td><h3 id="Appearance.CLOCK" class="add-link hide-from-toc">CLOCK</h3></td>
            <td><code>256</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.DISPLAY">
<td><h3 id="Appearance.DISPLAY" class="add-link hide-from-toc">DISPLAY</h3></td>
            <td><code>320</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.REMOTE_CONTROL">
<td><h3 id="Appearance.REMOTE_CONTROL" class="add-link hide-from-toc">REMOTE_CONTROL</h3></td>
            <td><code>384</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.EYE_GLASSES">
<td><h3 id="Appearance.EYE_GLASSES" class="add-link hide-from-toc">EYE_GLASSES</h3></td>
            <td><code>448</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.TAG">
<td><h3 id="Appearance.TAG" class="add-link hide-from-toc">TAG</h3></td>
            <td><code>512</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.KEYRING">
<td><h3 id="Appearance.KEYRING" class="add-link hide-from-toc">KEYRING</h3></td>
            <td><code>576</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.MEDIA_PLAYER">
<td><h3 id="Appearance.MEDIA_PLAYER" class="add-link hide-from-toc">MEDIA_PLAYER</h3></td>
            <td><code>640</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.BARCODE_SCANNER">
<td><h3 id="Appearance.BARCODE_SCANNER" class="add-link hide-from-toc">BARCODE_SCANNER</h3></td>
            <td><code>704</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.THERMOMETER">
<td><h3 id="Appearance.THERMOMETER" class="add-link hide-from-toc">THERMOMETER</h3></td>
            <td><code>768</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.THERMOMETER_EAR">
<td><h3 id="Appearance.THERMOMETER_EAR" class="add-link hide-from-toc">THERMOMETER_EAR</h3></td>
            <td><code>769</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.HEART_RATE_SENSOR">
<td><h3 id="Appearance.HEART_RATE_SENSOR" class="add-link hide-from-toc">HEART_RATE_SENSOR</h3></td>
            <td><code>832</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.HEART_RATE_SENSOR_BELT">
<td><h3 id="Appearance.HEART_RATE_SENSOR_BELT" class="add-link hide-from-toc">HEART_RATE_SENSOR_BELT</h3></td>
            <td><code>833</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.BLOOD_PRESSURE">
<td><h3 id="Appearance.BLOOD_PRESSURE" class="add-link hide-from-toc">BLOOD_PRESSURE</h3></td>
            <td><code>896</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.BLOOD_PRESSURE_ARM">
<td><h3 id="Appearance.BLOOD_PRESSURE_ARM" class="add-link hide-from-toc">BLOOD_PRESSURE_ARM</h3></td>
            <td><code>897</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.BLOOD_PRESSURE_WRIST">
<td><h3 id="Appearance.BLOOD_PRESSURE_WRIST" class="add-link hide-from-toc">BLOOD_PRESSURE_WRIST</h3></td>
            <td><code>898</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.HID">
<td><h3 id="Appearance.HID" class="add-link hide-from-toc">HID</h3></td>
            <td><code>960</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.HID_KEYBOARD">
<td><h3 id="Appearance.HID_KEYBOARD" class="add-link hide-from-toc">HID_KEYBOARD</h3></td>
            <td><code>961</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.HID_MOUSE">
<td><h3 id="Appearance.HID_MOUSE" class="add-link hide-from-toc">HID_MOUSE</h3></td>
            <td><code>962</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.HID_JOYSTICK">
<td><h3 id="Appearance.HID_JOYSTICK" class="add-link hide-from-toc">HID_JOYSTICK</h3></td>
            <td><code>963</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.HID_GAMEPAD">
<td><h3 id="Appearance.HID_GAMEPAD" class="add-link hide-from-toc">HID_GAMEPAD</h3></td>
            <td><code>964</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.HID_DIGITIZER_TABLET">
<td><h3 id="Appearance.HID_DIGITIZER_TABLET" class="add-link hide-from-toc">HID_DIGITIZER_TABLET</h3></td>
            <td><code>965</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.HID_CARD_READER">
<td><h3 id="Appearance.HID_CARD_READER" class="add-link hide-from-toc">HID_CARD_READER</h3></td>
            <td><code>966</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.HID_DIGITAL_PEN">
<td><h3 id="Appearance.HID_DIGITAL_PEN" class="add-link hide-from-toc">HID_DIGITAL_PEN</h3></td>
            <td><code>967</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.HID_BARCODE_SCANNER">
<td><h3 id="Appearance.HID_BARCODE_SCANNER" class="add-link hide-from-toc">HID_BARCODE_SCANNER</h3></td>
            <td><code>968</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.GLUCOSE_METER">
<td><h3 id="Appearance.GLUCOSE_METER" class="add-link hide-from-toc">GLUCOSE_METER</h3></td>
            <td><code>1024</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.RUNNING_WALKING_SENSOR">
<td><h3 id="Appearance.RUNNING_WALKING_SENSOR" class="add-link hide-from-toc">RUNNING_WALKING_SENSOR</h3></td>
            <td><code>1088</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.RUNNING_WALKING_SENSOR_IN_SHOE">
<td><h3 id="Appearance.RUNNING_WALKING_SENSOR_IN_SHOE" class="add-link hide-from-toc">RUNNING_WALKING_SENSOR_IN_SHOE</h3></td>
            <td><code>1089</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.RUNNING_WALKING_SENSOR_ON_SHOE">
<td><h3 id="Appearance.RUNNING_WALKING_SENSOR_ON_SHOE" class="add-link hide-from-toc">RUNNING_WALKING_SENSOR_ON_SHOE</h3></td>
            <td><code>1090</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.RUNNING_WALKING_SENSOR_ON_HIP">
<td><h3 id="Appearance.RUNNING_WALKING_SENSOR_ON_HIP" class="add-link hide-from-toc">RUNNING_WALKING_SENSOR_ON_HIP</h3></td>
            <td><code>1091</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.CYCLING">
<td><h3 id="Appearance.CYCLING" class="add-link hide-from-toc">CYCLING</h3></td>
            <td><code>1152</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.CYCLING_COMPUTER">
<td><h3 id="Appearance.CYCLING_COMPUTER" class="add-link hide-from-toc">CYCLING_COMPUTER</h3></td>
            <td><code>1153</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.CYCLING_SPEED_SENSOR">
<td><h3 id="Appearance.CYCLING_SPEED_SENSOR" class="add-link hide-from-toc">CYCLING_SPEED_SENSOR</h3></td>
            <td><code>1154</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.CYCLING_CADENCE_SENSOR">
<td><h3 id="Appearance.CYCLING_CADENCE_SENSOR" class="add-link hide-from-toc">CYCLING_CADENCE_SENSOR</h3></td>
            <td><code>1155</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.CYCLING_POWER_SENSOR">
<td><h3 id="Appearance.CYCLING_POWER_SENSOR" class="add-link hide-from-toc">CYCLING_POWER_SENSOR</h3></td>
            <td><code>1156</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.CYCLING_SPEED_AND_CADENCE_SENSOR">
<td><h3 id="Appearance.CYCLING_SPEED_AND_CADENCE_SENSOR" class="add-link hide-from-toc">CYCLING_SPEED_AND_CADENCE_SENSOR</h3></td>
            <td><code>1157</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.PULSE_OXIMETER">
<td><h3 id="Appearance.PULSE_OXIMETER" class="add-link hide-from-toc">PULSE_OXIMETER</h3></td>
            <td><code>3136</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.PULSE_OXIMETER_FINGERTIP">
<td><h3 id="Appearance.PULSE_OXIMETER_FINGERTIP" class="add-link hide-from-toc">PULSE_OXIMETER_FINGERTIP</h3></td>
            <td><code>3137</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.PULSE_OXIMETER_WRIST">
<td><h3 id="Appearance.PULSE_OXIMETER_WRIST" class="add-link hide-from-toc">PULSE_OXIMETER_WRIST</h3></td>
            <td><code>3138</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.WEIGHT_SCALE">
<td><h3 id="Appearance.WEIGHT_SCALE" class="add-link hide-from-toc">WEIGHT_SCALE</h3></td>
            <td><code>3200</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.PERSONAL_MOBILITY">
<td><h3 id="Appearance.PERSONAL_MOBILITY" class="add-link hide-from-toc">PERSONAL_MOBILITY</h3></td>
            <td><code>3264</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.PERSONAL_MOBILITY_WHEELCHAIR">
<td><h3 id="Appearance.PERSONAL_MOBILITY_WHEELCHAIR" class="add-link hide-from-toc">PERSONAL_MOBILITY_WHEELCHAIR</h3></td>
            <td><code>3265</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.PERSONAL_MOBILITY_SCOOTER">
<td><h3 id="Appearance.PERSONAL_MOBILITY_SCOOTER" class="add-link hide-from-toc">PERSONAL_MOBILITY_SCOOTER</h3></td>
            <td><code>3266</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.GLUCOSE_MONITOR">
<td><h3 id="Appearance.GLUCOSE_MONITOR" class="add-link hide-from-toc">GLUCOSE_MONITOR</h3></td>
            <td><code>3328</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.SPORTS_ACTIVITY">
<td><h3 id="Appearance.SPORTS_ACTIVITY" class="add-link hide-from-toc">SPORTS_ACTIVITY</h3></td>
            <td><code>5184</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.SPORTS_ACTIVITY_LOCATION_DISPLAY">
<td><h3 id="Appearance.SPORTS_ACTIVITY_LOCATION_DISPLAY" class="add-link hide-from-toc">SPORTS_ACTIVITY_LOCATION_DISPLAY</h3></td>
            <td><code>5185</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.SPORTS_ACTIVITY_LOCATION_AND_NAV_DISPLAY">
<td><h3 id="Appearance.SPORTS_ACTIVITY_LOCATION_AND_NAV_DISPLAY" class="add-link hide-from-toc">SPORTS_ACTIVITY_LOCATION_AND_NAV_DISPLAY</h3></td>
            <td><code>5186</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.SPORTS_ACTIVITY_LOCATION_POD">
<td><h3 id="Appearance.SPORTS_ACTIVITY_LOCATION_POD" class="add-link hide-from-toc">SPORTS_ACTIVITY_LOCATION_POD</h3></td>
            <td><code>5187</code></td>
            <td></td>
        </tr>
        <tr id="Appearance.SPORTS_ACTIVITY_LOCATION_AND_NAV_POD">
<td><h3 id="Appearance.SPORTS_ACTIVITY_LOCATION_AND_NAV_POD" class="add-link hide-from-toc">SPORTS_ACTIVITY_LOCATION_AND_NAV_POD</h3></td>
            <td><code>5188</code></td>
            <td></td>
        </tr>
</table>

### AssignedCodingFormat [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AssignedCodingFormat data-text="AssignedCodingFormat"}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth/coding_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/coding_format.fidl;l=9)*
<p>Coding Format, as specified by the Bluetooth SIG (see Assigned Numbers document for values):
https://www.bluetooth.com/specifications/assigned-numbers/</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 23</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AssignedCodingFormat.U_LAW_LOG">
<td><h3 id="AssignedCodingFormat.U_LAW_LOG" class="add-link hide-from-toc">U_LAW_LOG</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="AssignedCodingFormat.A_LAW_LOG">
<td><h3 id="AssignedCodingFormat.A_LAW_LOG" class="add-link hide-from-toc">A_LAW_LOG</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="AssignedCodingFormat.CVSD">
<td><h3 id="AssignedCodingFormat.CVSD" class="add-link hide-from-toc">CVSD</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="AssignedCodingFormat.TRANSPARENT">
<td><h3 id="AssignedCodingFormat.TRANSPARENT" class="add-link hide-from-toc">TRANSPARENT</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="AssignedCodingFormat.LINEAR_PCM">
<td><h3 id="AssignedCodingFormat.LINEAR_PCM" class="add-link hide-from-toc">LINEAR_PCM</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="AssignedCodingFormat.MSBC">
<td><h3 id="AssignedCodingFormat.MSBC" class="add-link hide-from-toc">MSBC</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="AssignedCodingFormat.LC3">
<td><h3 id="AssignedCodingFormat.LC3" class="add-link hide-from-toc">LC3</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="AssignedCodingFormat.G_729A">
<td><h3 id="AssignedCodingFormat.G_729A" class="add-link hide-from-toc">G_729A</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
</table>

### ChannelMode [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ChannelMode data-text="ChannelMode"}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/channel.fidl;l=59)*
<p>The supported channel modes of operation of an L2CAP channel.</p>
<p>For BR/EDR, this is used to specify preferred and accepted L2CAP channel
modes.  If the peer rejects a non-BASIC mode, the Bluetooth system will
attempt to open the channel in BASIC mode instead.</p>
<p>For LE, this is used to specify the exact channel mode to use, if the
peer rejects the requested mode, the channel will fail to be established.</p>
<p>For a description of each mode, see Core Spec v5.4, Vol 3, Part A, Section 2.4.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 23</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ChannelMode.BASIC">
<td><h3 id="ChannelMode.BASIC" class="add-link hide-from-toc">BASIC</h3></td>
            <td><code>1</code></td>
            <td><p>BR/EDR only.</p>
</td>
        </tr>
        <tr id="ChannelMode.ENHANCED_RETRANSMISSION">
<td><h3 id="ChannelMode.ENHANCED_RETRANSMISSION" class="add-link hide-from-toc">ENHANCED_RETRANSMISSION</h3></td>
            <td><code>2</code></td>
            <td><p>BR/EDR only.</p>
</td>
        </tr>
        <tr id="ChannelMode.LE_CREDIT_BASED_FLOW_CONTROL">
<td><h3 id="ChannelMode.LE_CREDIT_BASED_FLOW_CONTROL" class="add-link hide-from-toc">LE_CREDIT_BASED_FLOW_CONTROL</h3></td>
            <td><code>3</code></td>
            <td><p>LE only.</p>
</td>
        </tr>
        <tr id="ChannelMode.ENHANCED_CREDIT_BASED_FLOW_CONTROL">
<td><h3 id="ChannelMode.ENHANCED_CREDIT_BASED_FLOW_CONTROL" class="add-link hide-from-toc">ENHANCED_CREDIT_BASED_FLOW_CONTROL</h3></td>
            <td><code>4</code></td>
            <td><p>LE_only.</p>
</td>
        </tr>
</table>

### ConnectionRole [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ConnectionRole data-text="ConnectionRole"}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth/connection_role.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/connection_role.fidl;l=10)*
<p>Refers to the role of a Bluetooth device (local or peer) in a physical channel piconet. See
<a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/docs/vocabulary.md">Bluetooth Vocabulary Guide</a>
for more information.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ConnectionRole.CENTRAL">
<td><h3 id="ConnectionRole.CENTRAL" class="add-link hide-from-toc">CENTRAL</h3></td>
            <td><code>1</code></td>
            <td><p>The role of the device that defines the piconet physical channel in BR/EDR or the
"initiating" device in LE.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="ConnectionRole.PERIPHERAL">
<td><h3 id="ConnectionRole.PERIPHERAL" class="add-link hide-from-toc">PERIPHERAL</h3></td>
            <td><code>2</code></td>
            <td><p>The role of a device that synchronizes to the piconet physical channel in BR/EDR or the
"advertising" device in LE.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
</table>

### DataDirection [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DataDirection data-text="DataDirection"}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth/coding_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/coding_format.fidl;l=59)*
<p>Indicates direction of data in a stream. Note that these values do not correspond to constants
from the Bluetooth Core specification.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DataDirection.INPUT">
<td><h3 id="DataDirection.INPUT" class="add-link hide-from-toc">INPUT</h3></td>
            <td><code>1</code></td>
            <td><p>Host =&gt; Controller</p>
</td>
        </tr>
        <tr id="DataDirection.OUTPUT">
<td><h3 id="DataDirection.OUTPUT" class="add-link hide-from-toc">OUTPUT</h3></td>
            <td><code>2</code></td>
            <td><p>Controller =&gt; Host</p>
</td>
        </tr>
</table>

### ErrorCode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ErrorCode data-text="ErrorCode"}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth/deprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/deprecated.fidl;l=26)*
<p><b>DEPRECATED </b>- Use protocol specific error enums and zx.Status instead</p>
<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ErrorCode.UNKNOWN">
<td><h3 id="ErrorCode.UNKNOWN" class="add-link hide-from-toc">UNKNOWN</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="ErrorCode.FAILED">
<td><h3 id="ErrorCode.FAILED" class="add-link hide-from-toc">FAILED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ErrorCode.CANCELED">
<td><h3 id="ErrorCode.CANCELED" class="add-link hide-from-toc">CANCELED</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="ErrorCode.IN_PROGRESS">
<td><h3 id="ErrorCode.IN_PROGRESS" class="add-link hide-from-toc">IN_PROGRESS</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="ErrorCode.TIMED_OUT">
<td><h3 id="ErrorCode.TIMED_OUT" class="add-link hide-from-toc">TIMED_OUT</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="ErrorCode.NOT_FOUND">
<td><h3 id="ErrorCode.NOT_FOUND" class="add-link hide-from-toc">NOT_FOUND</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="ErrorCode.NOT_SUPPORTED">
<td><h3 id="ErrorCode.NOT_SUPPORTED" class="add-link hide-from-toc">NOT_SUPPORTED</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="ErrorCode.BLUETOOTH_NOT_AVAILABLE">
<td><h3 id="ErrorCode.BLUETOOTH_NOT_AVAILABLE" class="add-link hide-from-toc">BLUETOOTH_NOT_AVAILABLE</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="ErrorCode.BAD_STATE">
<td><h3 id="ErrorCode.BAD_STATE" class="add-link hide-from-toc">BAD_STATE</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="ErrorCode.INVALID_ARGUMENTS">
<td><h3 id="ErrorCode.INVALID_ARGUMENTS" class="add-link hide-from-toc">INVALID_ARGUMENTS</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="ErrorCode.ALREADY">
<td><h3 id="ErrorCode.ALREADY" class="add-link hide-from-toc">ALREADY</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="ErrorCode.PROTOCOL_ERROR">
<td><h3 id="ErrorCode.PROTOCOL_ERROR" class="add-link hide-from-toc">PROTOCOL_ERROR</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
</table>

### LogicalTransportType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#LogicalTransportType data-text="LogicalTransportType"}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth/coding_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/coding_format.fidl;l=71)*
<p>Logical transport types that may be used with encoded data streams. Note that these values do
not correspond to constants from the Bluetooth Core specification, nor are BR/EDR values
supported yet.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="LogicalTransportType.LE_CIS">
<td><h3 id="LogicalTransportType.LE_CIS" class="add-link hide-from-toc">LE_CIS</h3></td>
            <td><code>1</code></td>
            <td><p>LE CIS</p>
</td>
        </tr>
        <tr id="LogicalTransportType.LE_BIS">
<td><h3 id="LogicalTransportType.LE_BIS" class="add-link hide-from-toc">LE_BIS</h3></td>
            <td><code>2</code></td>
            <td><p>LE BIS</p>
</td>
        </tr>
</table>


## **TABLES**

### ChannelParameters  {#ChannelParameters data-text="ChannelParameters"}


*Defined in [fuchsia.bluetooth/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/channel.fidl;l=89)*
<p>The set of parameters to use or that were used to establish an L2CAP
connection-oriented channel.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 23</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ChannelParameters.channel_mode">
<td><h3 id="ChannelParameters.channel_mode" class="add-link hide-from-toc">1</h3></td>
            <td><code>channel_mode</code></td>
            <td>
                <code><a class='link' href='#ChannelMode'>ChannelMode</a></code>
            </td>
            <td><p>Optional.
For BR/EDR: If not provided, BASIC will be used.
For LE: If not provided, LE_CREDIT_BASED_FLOW_CONTROL will be used.</p>
</td>
        </tr>
        <tr id="ChannelParameters.max_rx_packet_size">
<td><h3 id="ChannelParameters.max_rx_packet_size" class="add-link hide-from-toc">2</h3></td>
            <td><code>max_rx_packet_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Maximum packet size this profile is capable of accepting. Must be &gt;= 48.
Optional. If not provided, the size will be determined by the Bluetooth
system. No guarantees are given regarding the size selected.</p>
</td>
        </tr>
        <tr id="ChannelParameters.security_requirements">
<td><h3 id="ChannelParameters.security_requirements" class="add-link hide-from-toc">3</h3></td>
            <td><code>security_requirements</code></td>
            <td>
                <code><a class='link' href='#SecurityRequirements'>SecurityRequirements</a></code>
            </td>
            <td><p>For BR/EDR: Minimum security requirements a link must have before this
channel can be created. The requirements provided here will be
attempted with the peer before the channel is established. If a peer
cannot provide the requirements, the channel is closed.
Optional. If not provided, then the only security property guaranteed
is encryption.</p>
<p>For LE: Unused, must not be present.</p>
</td>
        </tr>
        <tr id="ChannelParameters.flush_timeout">
<td><h3 id="ChannelParameters.flush_timeout" class="add-link hide-from-toc">4</h3></td>
            <td><code>flush_timeout</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>For BR/EDR: The flush timeout indicates the maximum amount of time a
data packet should be buffered in the controller before it is dropped.
A flush timeout of infinity can be used to mark packets as flushable
without any particular flush timeout.
Range: 1ms - 1,279ms (or ∞). Rounded down.
Optional. If not provided, no flush timeout and packets are not flushable.</p>
<p>For LE: Unused, must not be present.</p>
</td>
        </tr>
</table>

### CodecAttributes  {#CodecAttributes data-text="CodecAttributes"}


*Defined in [fuchsia.bluetooth/coding_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/coding_format.fidl;l=45)*
<p>Identifies a codec and its configuration that may be used with a data stream.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CodecAttributes.codec_id">
<td><h3 id="CodecAttributes.codec_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>codec_id</code></td>
            <td>
                <code><a class='link' href='#CodecId'>CodecId</a></code>
            </td>
            <td><p>Coding format.
Required.</p>
</td>
        </tr>
        <tr id="CodecAttributes.codec_configuration">
<td><h3 id="CodecAttributes.codec_configuration" class="add-link hide-from-toc">2</h3></td>
            <td><code>codec_configuration</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>Configuration data.
Optionally present, as determined by codec being used.</p>
</td>
        </tr>
</table>

### L2capChannelOffloadParameters  {#L2capChannelOffloadParameters data-text="L2capChannelOffloadParameters"}


*Defined in [fuchsia.bluetooth/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/channel.fidl;l=124)*
<p>Set of low-level L2CAP channel parameters needed to transfer control of
a channel to an offload processor.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="L2capChannelOffloadParameters.acl_connection_handle">
<td><h3 id="L2capChannelOffloadParameters.acl_connection_handle" class="add-link hide-from-toc">1</h3></td>
            <td><code>acl_connection_handle</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The HCI ACL connection handle to the peer over which this L2CAP channel exists.
Required.</p>
</td>
        </tr>
        <tr id="L2capChannelOffloadParameters.local_l2cap_channel_id">
<td><h3 id="L2capChannelOffloadParameters.local_l2cap_channel_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>local_l2cap_channel_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="L2capChannelOffloadParameters.remote_l2cap_channel_id">
<td><h3 id="L2capChannelOffloadParameters.remote_l2cap_channel_id" class="add-link hide-from-toc">3</h3></td>
            <td><code>remote_l2cap_channel_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="L2capChannelOffloadParameters.local_l2cap_maximum_payload_size">
<td><h3 id="L2capChannelOffloadParameters.local_l2cap_maximum_payload_size" class="add-link hide-from-toc">4</h3></td>
            <td><code>local_l2cap_maximum_payload_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The maximum payload size of a RX L2CAP PDU, not to be confused with the MTU of
application layer payloads.
Required.</p>
</td>
        </tr>
        <tr id="L2capChannelOffloadParameters.remote_l2cap_maximum_payload_size">
<td><h3 id="L2capChannelOffloadParameters.remote_l2cap_maximum_payload_size" class="add-link hide-from-toc">5</h3></td>
            <td><code>remote_l2cap_maximum_payload_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The maximum paylod size of a TX L2CAP PDU, not to be confused with the MTU of
application layer payloads.
Required.</p>
</td>
        </tr>
        <tr id="L2capChannelOffloadParameters.initial_tx_credits">
<td><h3 id="L2capChannelOffloadParameters.initial_tx_credits" class="add-link hide-from-toc">6</h3></td>
            <td><code>initial_tx_credits</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The initial number of TX flow control credits received from the peer.
Optional. Not present for channels without flow control.</p>
</td>
        </tr>
</table>

### SecurityRequirements  {#SecurityRequirements data-text="SecurityRequirements"}


*Defined in [fuchsia.bluetooth/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/channel.fidl;l=73)*
<p>Authentication and permission requirements to access an advertised service.
BR/EDR only.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 23</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SecurityRequirements.authentication_required">
<td><h3 id="SecurityRequirements.authentication_required" class="add-link hide-from-toc">1</h3></td>
            <td><code>authentication_required</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If present and true, the physical link must be authenticated with
on-path attacker protection to access this service.  If missing then
authentication is not required.</p>
</td>
        </tr>
        <tr id="SecurityRequirements.secure_connections_required">
<td><h3 id="SecurityRequirements.secure_connections_required" class="add-link hide-from-toc">2</h3></td>
            <td><code>secure_connections_required</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If present and true, the physical link must be encrypted with a Secure
Connections key to access this service if the host is capable.
Advertisement will fail if the host does not support Secure Connections.
See Core Spec v5.2, Vol 3, Part C, Section 5.2.2.8.</p>
</td>
        </tr>
</table>

### VendorCodingFormat  {#VendorCodingFormat data-text="VendorCodingFormat"}


*Defined in [fuchsia.bluetooth/coding_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/coding_format.fidl;l=22)*
<p>Vendor-defined coding format.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="VendorCodingFormat.company_id">
<td><h3 id="VendorCodingFormat.company_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>company_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Company ID, see Assigned Numbers document for values
https://www.bluetooth.com/specifications/assigned-numbers/
Required.</p>
</td>
        </tr>
        <tr id="VendorCodingFormat.vendor_id">
<td><h3 id="VendorCodingFormat.vendor_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>vendor_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Vendor-defined codec ID.
Required.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Channel_Receive_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Channel_Receive_Result data-text="Channel_Receive_Result"}
*Defined in [fuchsia.bluetooth/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/channel.fidl;l=29)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Channel_Receive_Result.response">
<td><h3 id="Channel_Receive_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Channel_Receive_Response'>Channel_Receive_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Channel_Receive_Result.framework_err">
<td><h3 id="Channel_Receive_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Channel_Send_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Channel_Send_Result data-text="Channel_Send_Result"}
*Defined in [fuchsia.bluetooth/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/channel.fidl;l=25)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Channel_Send_Result.response">
<td><h3 id="Channel_Send_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Channel_Send_Response'>Channel_Send_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Channel_Send_Result.framework_err">
<td><h3 id="Channel_Send_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Channel_WatchChannelParameters_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Channel_WatchChannelParameters_Result data-text="Channel_WatchChannelParameters_Result"}
*Defined in [fuchsia.bluetooth/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/channel.fidl;l=45)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Channel_WatchChannelParameters_Result.response">
<td><h3 id="Channel_WatchChannelParameters_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ChannelParameters'>ChannelParameters</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Channel_WatchChannelParameters_Result.framework_err">
<td><h3 id="Channel_WatchChannelParameters_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CodecId [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CodecId data-text="CodecId"}
*Defined in [fuchsia.bluetooth/coding_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/coding_format.fidl;l=35)*
<p>Specifies a coding format.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CodecId.assigned_format">
<td><h3 id="CodecId.assigned_format" class="add-link hide-from-toc">1</h3></td>
            <td><code>assigned_format</code></td>
            <td>
                <code><a class='link' href='#AssignedCodingFormat'>AssignedCodingFormat</a></code>
            </td>
            <td><p>Coding format defined by Bluetooth SIG.</p>
</td>
        </tr>
        <tr id="CodecId.vendor_format">
<td><h3 id="CodecId.vendor_format" class="add-link hide-from-toc">2</h3></td>
            <td><code>vendor_format</code></td>
            <td>
                <code><a class='link' href='#VendorCodingFormat'>VendorCodingFormat</a></code>
            </td>
            <td><p>Coding format defined by vendor.</p>
</td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAJOR_DEVICE_CLASS_AUDIO_VIDEO">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=24">MAJOR_DEVICE_CLASS_AUDIO_VIDEO</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAJOR_DEVICE_CLASS_COMPUTER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=21">MAJOR_DEVICE_CLASS_COMPUTER</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAJOR_DEVICE_CLASS_HEALTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=29">MAJOR_DEVICE_CLASS_HEALTH</a></td>
                <td>
                    <code>2304</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAJOR_DEVICE_CLASS_IMAGING">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=26">MAJOR_DEVICE_CLASS_IMAGING</a></td>
                <td>
                    <code>1536</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAJOR_DEVICE_CLASS_LAN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=23">MAJOR_DEVICE_CLASS_LAN</a></td>
                <td>
                    <code>768</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAJOR_DEVICE_CLASS_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=18">MAJOR_DEVICE_CLASS_MASK</a></td>
                <td>
                    <code>7936</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Constants for the major device class field. The major device class is defined by bits 12-8.</p>
</td>
        </tr>
        <tr id="MAJOR_DEVICE_CLASS_MISCELLANEOUS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=20">MAJOR_DEVICE_CLASS_MISCELLANEOUS</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAJOR_DEVICE_CLASS_PERIPHERAL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=25">MAJOR_DEVICE_CLASS_PERIPHERAL</a></td>
                <td>
                    <code>1280</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAJOR_DEVICE_CLASS_PHONE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=22">MAJOR_DEVICE_CLASS_PHONE</a></td>
                <td>
                    <code>512</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAJOR_DEVICE_CLASS_TOY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=28">MAJOR_DEVICE_CLASS_TOY</a></td>
                <td>
                    <code>2048</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAJOR_DEVICE_CLASS_UNCATEGORIZED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=30">MAJOR_DEVICE_CLASS_UNCATEGORIZED</a></td>
                <td>
                    <code>7936</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAJOR_DEVICE_CLASS_WEARABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=27">MAJOR_DEVICE_CLASS_WEARABLE</a></td>
                <td>
                    <code>1792</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_DEVICE_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_name.fidl;l=8">MAX_DEVICE_NAME_LENGTH</a></td>
                <td>
                    <code>248</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The maximum length of a device name. This value was selected based on the HCI and GAP
specifications (Core Spec v5.2, Vol 4, Part E, Section 7.3.11 and Vol 3, Part C, Section 12.1).</p>
</td>
        </tr>
        <tr id="UUID_STRING_REPRESENTATION_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/deprecated.fidl;l=68">UUID_STRING_REPRESENTATION_LENGTH</a></td>
                <td>
                    <code>36</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The size of the standard string representation for a UUID. This value is based on the canonical
36-character 8-4-4-4-12 format defined in IETF RFC4122 Section 3.</p>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DeviceName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_name.fidl;l=11">DeviceName</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_DEVICE_NAME_LENGTH'>MAX_DEVICE_NAME_LENGTH</a></code>]</td>
            <td><p>Alias for a Bluetooth device name.</p>
</td>
        </tr>
        <tr id="PeerIdString">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/deprecated.fidl;l=74">PeerIdString</a></td>
            <td>
                <code>string</code>[<code>16</code>]</td>
            <td><p><b>DEPRECATED </b>- Use fuchsia.bluetooth/PeerId instead</p></td>
        </tr>
        <tr id="UuidString">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/deprecated.fidl;l=71">UuidString</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#UUID_STRING_REPRESENTATION_LENGTH'>UUID_STRING_REPRESENTATION_LENGTH</a></code>]</td>
            <td><p><b>DEPRECATED </b>- Use fuchsia.bluetooth/Uuid instead</p></td>
        </tr>
</table>
