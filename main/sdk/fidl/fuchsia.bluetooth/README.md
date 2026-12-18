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
See the Bluetooth SIG Assigned Numbers document:
https://www.bluetooth.com/specifications/assigned-numbers/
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
        <tr id="Appearance.COMPUTER_DESKTOP_WORKSTATION">
<td><h3 id="Appearance.COMPUTER_DESKTOP_WORKSTATION" class="add-link hide-from-toc">COMPUTER_DESKTOP_WORKSTATION</h3></td>
            <td><code>129</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COMPUTER_SERVER_CLASS">
<td><h3 id="Appearance.COMPUTER_SERVER_CLASS" class="add-link hide-from-toc">COMPUTER_SERVER_CLASS</h3></td>
            <td><code>130</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COMPUTER_LAPTOP">
<td><h3 id="Appearance.COMPUTER_LAPTOP" class="add-link hide-from-toc">COMPUTER_LAPTOP</h3></td>
            <td><code>131</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COMPUTER_HANDHELD_PC_PDA_CLAMSHELL">
<td><h3 id="Appearance.COMPUTER_HANDHELD_PC_PDA_CLAMSHELL" class="add-link hide-from-toc">COMPUTER_HANDHELD_PC_PDA_CLAMSHELL</h3></td>
            <td><code>132</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COMPUTER_PALM_SIZE_PC_PDA">
<td><h3 id="Appearance.COMPUTER_PALM_SIZE_PC_PDA" class="add-link hide-from-toc">COMPUTER_PALM_SIZE_PC_PDA</h3></td>
            <td><code>133</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COMPUTER_WEARABLE_COMPUTER_WATCH_SIZE">
<td><h3 id="Appearance.COMPUTER_WEARABLE_COMPUTER_WATCH_SIZE" class="add-link hide-from-toc">COMPUTER_WEARABLE_COMPUTER_WATCH_SIZE</h3></td>
            <td><code>134</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COMPUTER_TABLET">
<td><h3 id="Appearance.COMPUTER_TABLET" class="add-link hide-from-toc">COMPUTER_TABLET</h3></td>
            <td><code>135</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COMPUTER_DOCKING_STATION">
<td><h3 id="Appearance.COMPUTER_DOCKING_STATION" class="add-link hide-from-toc">COMPUTER_DOCKING_STATION</h3></td>
            <td><code>136</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COMPUTER_ALL_IN_ONE">
<td><h3 id="Appearance.COMPUTER_ALL_IN_ONE" class="add-link hide-from-toc">COMPUTER_ALL_IN_ONE</h3></td>
            <td><code>137</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COMPUTER_BLADE_SERVER">
<td><h3 id="Appearance.COMPUTER_BLADE_SERVER" class="add-link hide-from-toc">COMPUTER_BLADE_SERVER</h3></td>
            <td><code>138</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COMPUTER_CONVERTIBLE">
<td><h3 id="Appearance.COMPUTER_CONVERTIBLE" class="add-link hide-from-toc">COMPUTER_CONVERTIBLE</h3></td>
            <td><code>139</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COMPUTER_DETACHABLE">
<td><h3 id="Appearance.COMPUTER_DETACHABLE" class="add-link hide-from-toc">COMPUTER_DETACHABLE</h3></td>
            <td><code>140</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COMPUTER_IOT_GATEWAY">
<td><h3 id="Appearance.COMPUTER_IOT_GATEWAY" class="add-link hide-from-toc">COMPUTER_IOT_GATEWAY</h3></td>
            <td><code>141</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COMPUTER_MINI_PC">
<td><h3 id="Appearance.COMPUTER_MINI_PC" class="add-link hide-from-toc">COMPUTER_MINI_PC</h3></td>
            <td><code>142</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COMPUTER_STICK_PC">
<td><h3 id="Appearance.COMPUTER_STICK_PC" class="add-link hide-from-toc">COMPUTER_STICK_PC</h3></td>
            <td><code>143</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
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
        <tr id="Appearance.WATCH_SMARTWATCH">
<td><h3 id="Appearance.WATCH_SMARTWATCH" class="add-link hide-from-toc">WATCH_SMARTWATCH</h3></td>
            <td><code>194</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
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
        <tr id="Appearance.HID_TOUCHPAD">
<td><h3 id="Appearance.HID_TOUCHPAD" class="add-link hide-from-toc">HID_TOUCHPAD</h3></td>
            <td><code>969</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HID_PRESENTATION_REMOTE">
<td><h3 id="Appearance.HID_PRESENTATION_REMOTE" class="add-link hide-from-toc">HID_PRESENTATION_REMOTE</h3></td>
            <td><code>970</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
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
        <tr id="Appearance.CONTROL_DEVICE">
<td><h3 id="Appearance.CONTROL_DEVICE" class="add-link hide-from-toc">CONTROL_DEVICE</h3></td>
            <td><code>1216</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.CONTROL_DEVICE_SWITCH">
<td><h3 id="Appearance.CONTROL_DEVICE_SWITCH" class="add-link hide-from-toc">CONTROL_DEVICE_SWITCH</h3></td>
            <td><code>1217</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.CONTROL_DEVICE_MULTI_SWITCH">
<td><h3 id="Appearance.CONTROL_DEVICE_MULTI_SWITCH" class="add-link hide-from-toc">CONTROL_DEVICE_MULTI_SWITCH</h3></td>
            <td><code>1218</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.CONTROL_DEVICE_BUTTON">
<td><h3 id="Appearance.CONTROL_DEVICE_BUTTON" class="add-link hide-from-toc">CONTROL_DEVICE_BUTTON</h3></td>
            <td><code>1219</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.CONTROL_DEVICE_SLIDER">
<td><h3 id="Appearance.CONTROL_DEVICE_SLIDER" class="add-link hide-from-toc">CONTROL_DEVICE_SLIDER</h3></td>
            <td><code>1220</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.CONTROL_DEVICE_ROTARY_SWITCH">
<td><h3 id="Appearance.CONTROL_DEVICE_ROTARY_SWITCH" class="add-link hide-from-toc">CONTROL_DEVICE_ROTARY_SWITCH</h3></td>
            <td><code>1221</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.CONTROL_DEVICE_TOUCH_PANEL">
<td><h3 id="Appearance.CONTROL_DEVICE_TOUCH_PANEL" class="add-link hide-from-toc">CONTROL_DEVICE_TOUCH_PANEL</h3></td>
            <td><code>1222</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.CONTROL_DEVICE_SINGLE_SWITCH">
<td><h3 id="Appearance.CONTROL_DEVICE_SINGLE_SWITCH" class="add-link hide-from-toc">CONTROL_DEVICE_SINGLE_SWITCH</h3></td>
            <td><code>1223</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.CONTROL_DEVICE_DOUBLE_SWITCH">
<td><h3 id="Appearance.CONTROL_DEVICE_DOUBLE_SWITCH" class="add-link hide-from-toc">CONTROL_DEVICE_DOUBLE_SWITCH</h3></td>
            <td><code>1224</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.CONTROL_DEVICE_TRIPLE_SWITCH">
<td><h3 id="Appearance.CONTROL_DEVICE_TRIPLE_SWITCH" class="add-link hide-from-toc">CONTROL_DEVICE_TRIPLE_SWITCH</h3></td>
            <td><code>1225</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.CONTROL_DEVICE_BATTERY_SWITCH">
<td><h3 id="Appearance.CONTROL_DEVICE_BATTERY_SWITCH" class="add-link hide-from-toc">CONTROL_DEVICE_BATTERY_SWITCH</h3></td>
            <td><code>1226</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.CONTROL_DEVICE_ENERGY_HARVESTING_SWITCH">
<td><h3 id="Appearance.CONTROL_DEVICE_ENERGY_HARVESTING_SWITCH" class="add-link hide-from-toc">CONTROL_DEVICE_ENERGY_HARVESTING_SWITCH</h3></td>
            <td><code>1227</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.CONTROL_DEVICE_PUSH_BUTTON">
<td><h3 id="Appearance.CONTROL_DEVICE_PUSH_BUTTON" class="add-link hide-from-toc">CONTROL_DEVICE_PUSH_BUTTON</h3></td>
            <td><code>1228</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.CONTROL_DEVICE_DIAL">
<td><h3 id="Appearance.CONTROL_DEVICE_DIAL" class="add-link hide-from-toc">CONTROL_DEVICE_DIAL</h3></td>
            <td><code>1229</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.NETWORK_DEVICE">
<td><h3 id="Appearance.NETWORK_DEVICE" class="add-link hide-from-toc">NETWORK_DEVICE</h3></td>
            <td><code>1280</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.NETWORK_DEVICE_ACCESS_POINT">
<td><h3 id="Appearance.NETWORK_DEVICE_ACCESS_POINT" class="add-link hide-from-toc">NETWORK_DEVICE_ACCESS_POINT</h3></td>
            <td><code>1281</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.NETWORK_DEVICE_MESH_DEVICE">
<td><h3 id="Appearance.NETWORK_DEVICE_MESH_DEVICE" class="add-link hide-from-toc">NETWORK_DEVICE_MESH_DEVICE</h3></td>
            <td><code>1282</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.NETWORK_DEVICE_MESH_NETWORK_PROXY">
<td><h3 id="Appearance.NETWORK_DEVICE_MESH_NETWORK_PROXY" class="add-link hide-from-toc">NETWORK_DEVICE_MESH_NETWORK_PROXY</h3></td>
            <td><code>1283</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR">
<td><h3 id="Appearance.SENSOR" class="add-link hide-from-toc">SENSOR</h3></td>
            <td><code>1344</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_MOTION">
<td><h3 id="Appearance.SENSOR_MOTION" class="add-link hide-from-toc">SENSOR_MOTION</h3></td>
            <td><code>1345</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_AIR_QUALITY">
<td><h3 id="Appearance.SENSOR_AIR_QUALITY" class="add-link hide-from-toc">SENSOR_AIR_QUALITY</h3></td>
            <td><code>1346</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_TEMPERATURE">
<td><h3 id="Appearance.SENSOR_TEMPERATURE" class="add-link hide-from-toc">SENSOR_TEMPERATURE</h3></td>
            <td><code>1347</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_HUMIDITY">
<td><h3 id="Appearance.SENSOR_HUMIDITY" class="add-link hide-from-toc">SENSOR_HUMIDITY</h3></td>
            <td><code>1348</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_LEAK">
<td><h3 id="Appearance.SENSOR_LEAK" class="add-link hide-from-toc">SENSOR_LEAK</h3></td>
            <td><code>1349</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_SMOKE">
<td><h3 id="Appearance.SENSOR_SMOKE" class="add-link hide-from-toc">SENSOR_SMOKE</h3></td>
            <td><code>1350</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_OCCUPANCY">
<td><h3 id="Appearance.SENSOR_OCCUPANCY" class="add-link hide-from-toc">SENSOR_OCCUPANCY</h3></td>
            <td><code>1351</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_CONTACT">
<td><h3 id="Appearance.SENSOR_CONTACT" class="add-link hide-from-toc">SENSOR_CONTACT</h3></td>
            <td><code>1352</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_CARBON_MONOXIDE">
<td><h3 id="Appearance.SENSOR_CARBON_MONOXIDE" class="add-link hide-from-toc">SENSOR_CARBON_MONOXIDE</h3></td>
            <td><code>1353</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_CARBON_DIOXIDE">
<td><h3 id="Appearance.SENSOR_CARBON_DIOXIDE" class="add-link hide-from-toc">SENSOR_CARBON_DIOXIDE</h3></td>
            <td><code>1354</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_AMBIENT_LIGHT">
<td><h3 id="Appearance.SENSOR_AMBIENT_LIGHT" class="add-link hide-from-toc">SENSOR_AMBIENT_LIGHT</h3></td>
            <td><code>1355</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_ENERGY">
<td><h3 id="Appearance.SENSOR_ENERGY" class="add-link hide-from-toc">SENSOR_ENERGY</h3></td>
            <td><code>1356</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_COLOR_LIGHT">
<td><h3 id="Appearance.SENSOR_COLOR_LIGHT" class="add-link hide-from-toc">SENSOR_COLOR_LIGHT</h3></td>
            <td><code>1357</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_RAIN">
<td><h3 id="Appearance.SENSOR_RAIN" class="add-link hide-from-toc">SENSOR_RAIN</h3></td>
            <td><code>1358</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_FIRE">
<td><h3 id="Appearance.SENSOR_FIRE" class="add-link hide-from-toc">SENSOR_FIRE</h3></td>
            <td><code>1359</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_WIND">
<td><h3 id="Appearance.SENSOR_WIND" class="add-link hide-from-toc">SENSOR_WIND</h3></td>
            <td><code>1360</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_PROXIMITY">
<td><h3 id="Appearance.SENSOR_PROXIMITY" class="add-link hide-from-toc">SENSOR_PROXIMITY</h3></td>
            <td><code>1361</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_MULTI">
<td><h3 id="Appearance.SENSOR_MULTI" class="add-link hide-from-toc">SENSOR_MULTI</h3></td>
            <td><code>1362</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_FLUSH_MOUNTED">
<td><h3 id="Appearance.SENSOR_FLUSH_MOUNTED" class="add-link hide-from-toc">SENSOR_FLUSH_MOUNTED</h3></td>
            <td><code>1363</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_CEILING_MOUNTED">
<td><h3 id="Appearance.SENSOR_CEILING_MOUNTED" class="add-link hide-from-toc">SENSOR_CEILING_MOUNTED</h3></td>
            <td><code>1364</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_WALL_MOUNTED">
<td><h3 id="Appearance.SENSOR_WALL_MOUNTED" class="add-link hide-from-toc">SENSOR_WALL_MOUNTED</h3></td>
            <td><code>1365</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_MULTISENSOR">
<td><h3 id="Appearance.SENSOR_MULTISENSOR" class="add-link hide-from-toc">SENSOR_MULTISENSOR</h3></td>
            <td><code>1366</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_ENERGY_METER">
<td><h3 id="Appearance.SENSOR_ENERGY_METER" class="add-link hide-from-toc">SENSOR_ENERGY_METER</h3></td>
            <td><code>1367</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_FLAME_DETECTOR">
<td><h3 id="Appearance.SENSOR_FLAME_DETECTOR" class="add-link hide-from-toc">SENSOR_FLAME_DETECTOR</h3></td>
            <td><code>1368</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SENSOR_VEHICLE_TIRE_PRESSURE">
<td><h3 id="Appearance.SENSOR_VEHICLE_TIRE_PRESSURE" class="add-link hide-from-toc">SENSOR_VEHICLE_TIRE_PRESSURE</h3></td>
            <td><code>1369</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES">
<td><h3 id="Appearance.LIGHT_FIXTURES" class="add-link hide-from-toc">LIGHT_FIXTURES</h3></td>
            <td><code>1408</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_WALL_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_WALL_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_WALL_LIGHT</h3></td>
            <td><code>1409</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_CEILING_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_CEILING_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_CEILING_LIGHT</h3></td>
            <td><code>1410</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_FLOOR_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_FLOOR_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_FLOOR_LIGHT</h3></td>
            <td><code>1411</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_CABINET_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_CABINET_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_CABINET_LIGHT</h3></td>
            <td><code>1412</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_DESK_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_DESK_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_DESK_LIGHT</h3></td>
            <td><code>1413</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_TROFFER_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_TROFFER_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_TROFFER_LIGHT</h3></td>
            <td><code>1414</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_PENDANT_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_PENDANT_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_PENDANT_LIGHT</h3></td>
            <td><code>1415</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_IN_GROUND_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_IN_GROUND_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_IN_GROUND_LIGHT</h3></td>
            <td><code>1416</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_FLOOD_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_FLOOD_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_FLOOD_LIGHT</h3></td>
            <td><code>1417</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_UNDERWATER_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_UNDERWATER_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_UNDERWATER_LIGHT</h3></td>
            <td><code>1418</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_BOLLARD_WITH_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_BOLLARD_WITH_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_BOLLARD_WITH_LIGHT</h3></td>
            <td><code>1419</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_PATHWAY_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_PATHWAY_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_PATHWAY_LIGHT</h3></td>
            <td><code>1420</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_GARDEN_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_GARDEN_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_GARDEN_LIGHT</h3></td>
            <td><code>1421</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_POLE_TOP_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_POLE_TOP_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_POLE_TOP_LIGHT</h3></td>
            <td><code>1422</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_SPOTLIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_SPOTLIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_SPOTLIGHT</h3></td>
            <td><code>1423</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_LINEAR_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_LINEAR_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_LINEAR_LIGHT</h3></td>
            <td><code>1424</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_STREET_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_STREET_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_STREET_LIGHT</h3></td>
            <td><code>1425</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_SHELVES_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_SHELVES_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_SHELVES_LIGHT</h3></td>
            <td><code>1426</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_BAY_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_BAY_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_BAY_LIGHT</h3></td>
            <td><code>1427</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_EMERGENCY_EXIT_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_EMERGENCY_EXIT_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_EMERGENCY_EXIT_LIGHT</h3></td>
            <td><code>1428</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_LIGHT_CONTROLLER">
<td><h3 id="Appearance.LIGHT_FIXTURES_LIGHT_CONTROLLER" class="add-link hide-from-toc">LIGHT_FIXTURES_LIGHT_CONTROLLER</h3></td>
            <td><code>1429</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_LIGHT_DRIVER">
<td><h3 id="Appearance.LIGHT_FIXTURES_LIGHT_DRIVER" class="add-link hide-from-toc">LIGHT_FIXTURES_LIGHT_DRIVER</h3></td>
            <td><code>1430</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_BULB">
<td><h3 id="Appearance.LIGHT_FIXTURES_BULB" class="add-link hide-from-toc">LIGHT_FIXTURES_BULB</h3></td>
            <td><code>1431</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_LOW_BAY_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_LOW_BAY_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_LOW_BAY_LIGHT</h3></td>
            <td><code>1432</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_FIXTURES_HIGH_BAY_LIGHT">
<td><h3 id="Appearance.LIGHT_FIXTURES_HIGH_BAY_LIGHT" class="add-link hide-from-toc">LIGHT_FIXTURES_HIGH_BAY_LIGHT</h3></td>
            <td><code>1433</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.FAN">
<td><h3 id="Appearance.FAN" class="add-link hide-from-toc">FAN</h3></td>
            <td><code>1472</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.FAN_CEILING">
<td><h3 id="Appearance.FAN_CEILING" class="add-link hide-from-toc">FAN_CEILING</h3></td>
            <td><code>1473</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.FAN_AXIAL">
<td><h3 id="Appearance.FAN_AXIAL" class="add-link hide-from-toc">FAN_AXIAL</h3></td>
            <td><code>1474</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.FAN_EXHAUST">
<td><h3 id="Appearance.FAN_EXHAUST" class="add-link hide-from-toc">FAN_EXHAUST</h3></td>
            <td><code>1475</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.FAN_PEDESTAL">
<td><h3 id="Appearance.FAN_PEDESTAL" class="add-link hide-from-toc">FAN_PEDESTAL</h3></td>
            <td><code>1476</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.FAN_DESK">
<td><h3 id="Appearance.FAN_DESK" class="add-link hide-from-toc">FAN_DESK</h3></td>
            <td><code>1477</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.FAN_WALL">
<td><h3 id="Appearance.FAN_WALL" class="add-link hide-from-toc">FAN_WALL</h3></td>
            <td><code>1478</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HVAC">
<td><h3 id="Appearance.HVAC" class="add-link hide-from-toc">HVAC</h3></td>
            <td><code>1536</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HVAC_THERMOSTAT">
<td><h3 id="Appearance.HVAC_THERMOSTAT" class="add-link hide-from-toc">HVAC_THERMOSTAT</h3></td>
            <td><code>1537</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HVAC_HUMIDIFIER">
<td><h3 id="Appearance.HVAC_HUMIDIFIER" class="add-link hide-from-toc">HVAC_HUMIDIFIER</h3></td>
            <td><code>1538</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HVAC_DE_HUMIDIFIER">
<td><h3 id="Appearance.HVAC_DE_HUMIDIFIER" class="add-link hide-from-toc">HVAC_DE_HUMIDIFIER</h3></td>
            <td><code>1539</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HVAC_HEATER">
<td><h3 id="Appearance.HVAC_HEATER" class="add-link hide-from-toc">HVAC_HEATER</h3></td>
            <td><code>1540</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HVAC_RADIATOR">
<td><h3 id="Appearance.HVAC_RADIATOR" class="add-link hide-from-toc">HVAC_RADIATOR</h3></td>
            <td><code>1541</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HVAC_BOILER">
<td><h3 id="Appearance.HVAC_BOILER" class="add-link hide-from-toc">HVAC_BOILER</h3></td>
            <td><code>1542</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HVAC_HEAT_PUMP">
<td><h3 id="Appearance.HVAC_HEAT_PUMP" class="add-link hide-from-toc">HVAC_HEAT_PUMP</h3></td>
            <td><code>1543</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HVAC_INFRARED_HEATER">
<td><h3 id="Appearance.HVAC_INFRARED_HEATER" class="add-link hide-from-toc">HVAC_INFRARED_HEATER</h3></td>
            <td><code>1544</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HVAC_RADIANT_PANEL_HEATER">
<td><h3 id="Appearance.HVAC_RADIANT_PANEL_HEATER" class="add-link hide-from-toc">HVAC_RADIANT_PANEL_HEATER</h3></td>
            <td><code>1545</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HVAC_FAN_HEATER">
<td><h3 id="Appearance.HVAC_FAN_HEATER" class="add-link hide-from-toc">HVAC_FAN_HEATER</h3></td>
            <td><code>1546</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HVAC_AIR_CURTAIN">
<td><h3 id="Appearance.HVAC_AIR_CURTAIN" class="add-link hide-from-toc">HVAC_AIR_CURTAIN</h3></td>
            <td><code>1547</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AIR_CONDITIONING">
<td><h3 id="Appearance.AIR_CONDITIONING" class="add-link hide-from-toc">AIR_CONDITIONING</h3></td>
            <td><code>1600</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HUMIDIFIER">
<td><h3 id="Appearance.HUMIDIFIER" class="add-link hide-from-toc">HUMIDIFIER</h3></td>
            <td><code>1664</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HEATING">
<td><h3 id="Appearance.HEATING" class="add-link hide-from-toc">HEATING</h3></td>
            <td><code>1728</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HEATING_RADIATOR">
<td><h3 id="Appearance.HEATING_RADIATOR" class="add-link hide-from-toc">HEATING_RADIATOR</h3></td>
            <td><code>1729</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HEATING_BOILER">
<td><h3 id="Appearance.HEATING_BOILER" class="add-link hide-from-toc">HEATING_BOILER</h3></td>
            <td><code>1730</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HEATING_HEAT_PUMP">
<td><h3 id="Appearance.HEATING_HEAT_PUMP" class="add-link hide-from-toc">HEATING_HEAT_PUMP</h3></td>
            <td><code>1731</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HEATING_INFRARED_HEATER">
<td><h3 id="Appearance.HEATING_INFRARED_HEATER" class="add-link hide-from-toc">HEATING_INFRARED_HEATER</h3></td>
            <td><code>1732</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HEATING_RADIANT_PANEL_HEATER">
<td><h3 id="Appearance.HEATING_RADIANT_PANEL_HEATER" class="add-link hide-from-toc">HEATING_RADIANT_PANEL_HEATER</h3></td>
            <td><code>1733</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HEATING_FAN_HEATER">
<td><h3 id="Appearance.HEATING_FAN_HEATER" class="add-link hide-from-toc">HEATING_FAN_HEATER</h3></td>
            <td><code>1734</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HEATING_AIR_CURTAIN">
<td><h3 id="Appearance.HEATING_AIR_CURTAIN" class="add-link hide-from-toc">HEATING_AIR_CURTAIN</h3></td>
            <td><code>1735</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.ACCESS_CONTROL">
<td><h3 id="Appearance.ACCESS_CONTROL" class="add-link hide-from-toc">ACCESS_CONTROL</h3></td>
            <td><code>1792</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.ACCESS_CONTROL_ACCESS_DOOR">
<td><h3 id="Appearance.ACCESS_CONTROL_ACCESS_DOOR" class="add-link hide-from-toc">ACCESS_CONTROL_ACCESS_DOOR</h3></td>
            <td><code>1793</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.ACCESS_CONTROL_GARAGE_DOOR">
<td><h3 id="Appearance.ACCESS_CONTROL_GARAGE_DOOR" class="add-link hide-from-toc">ACCESS_CONTROL_GARAGE_DOOR</h3></td>
            <td><code>1794</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.ACCESS_CONTROL_EMERGENCY_EXIT_DOOR">
<td><h3 id="Appearance.ACCESS_CONTROL_EMERGENCY_EXIT_DOOR" class="add-link hide-from-toc">ACCESS_CONTROL_EMERGENCY_EXIT_DOOR</h3></td>
            <td><code>1795</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.ACCESS_CONTROL_ACCESS_LOCK">
<td><h3 id="Appearance.ACCESS_CONTROL_ACCESS_LOCK" class="add-link hide-from-toc">ACCESS_CONTROL_ACCESS_LOCK</h3></td>
            <td><code>1796</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.ACCESS_CONTROL_ELEVATOR">
<td><h3 id="Appearance.ACCESS_CONTROL_ELEVATOR" class="add-link hide-from-toc">ACCESS_CONTROL_ELEVATOR</h3></td>
            <td><code>1797</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.ACCESS_CONTROL_WINDOW">
<td><h3 id="Appearance.ACCESS_CONTROL_WINDOW" class="add-link hide-from-toc">ACCESS_CONTROL_WINDOW</h3></td>
            <td><code>1798</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.ACCESS_CONTROL_ENTRANCE_GATE">
<td><h3 id="Appearance.ACCESS_CONTROL_ENTRANCE_GATE" class="add-link hide-from-toc">ACCESS_CONTROL_ENTRANCE_GATE</h3></td>
            <td><code>1799</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.ACCESS_CONTROL_DOOR_LOCK">
<td><h3 id="Appearance.ACCESS_CONTROL_DOOR_LOCK" class="add-link hide-from-toc">ACCESS_CONTROL_DOOR_LOCK</h3></td>
            <td><code>1800</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.ACCESS_CONTROL_LOCKER">
<td><h3 id="Appearance.ACCESS_CONTROL_LOCKER" class="add-link hide-from-toc">ACCESS_CONTROL_LOCKER</h3></td>
            <td><code>1801</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_DEVICE">
<td><h3 id="Appearance.MOTORIZED_DEVICE" class="add-link hide-from-toc">MOTORIZED_DEVICE</h3></td>
            <td><code>1856</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_DEVICE_MOTORIZED_GATE">
<td><h3 id="Appearance.MOTORIZED_DEVICE_MOTORIZED_GATE" class="add-link hide-from-toc">MOTORIZED_DEVICE_MOTORIZED_GATE</h3></td>
            <td><code>1857</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_DEVICE_AWNING">
<td><h3 id="Appearance.MOTORIZED_DEVICE_AWNING" class="add-link hide-from-toc">MOTORIZED_DEVICE_AWNING</h3></td>
            <td><code>1858</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_DEVICE_BLINDS_OR_SHADES">
<td><h3 id="Appearance.MOTORIZED_DEVICE_BLINDS_OR_SHADES" class="add-link hide-from-toc">MOTORIZED_DEVICE_BLINDS_OR_SHADES</h3></td>
            <td><code>1859</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_DEVICE_CURTAINS">
<td><h3 id="Appearance.MOTORIZED_DEVICE_CURTAINS" class="add-link hide-from-toc">MOTORIZED_DEVICE_CURTAINS</h3></td>
            <td><code>1860</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_DEVICE_SCREEN">
<td><h3 id="Appearance.MOTORIZED_DEVICE_SCREEN" class="add-link hide-from-toc">MOTORIZED_DEVICE_SCREEN</h3></td>
            <td><code>1861</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.POWER_DEVICE">
<td><h3 id="Appearance.POWER_DEVICE" class="add-link hide-from-toc">POWER_DEVICE</h3></td>
            <td><code>1920</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.POWER_DEVICE_POWER_OUTLET">
<td><h3 id="Appearance.POWER_DEVICE_POWER_OUTLET" class="add-link hide-from-toc">POWER_DEVICE_POWER_OUTLET</h3></td>
            <td><code>1921</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.POWER_DEVICE_POWER_STRIP">
<td><h3 id="Appearance.POWER_DEVICE_POWER_STRIP" class="add-link hide-from-toc">POWER_DEVICE_POWER_STRIP</h3></td>
            <td><code>1922</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.POWER_DEVICE_PLUG">
<td><h3 id="Appearance.POWER_DEVICE_PLUG" class="add-link hide-from-toc">POWER_DEVICE_PLUG</h3></td>
            <td><code>1923</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.POWER_DEVICE_POWER_SUPPLY">
<td><h3 id="Appearance.POWER_DEVICE_POWER_SUPPLY" class="add-link hide-from-toc">POWER_DEVICE_POWER_SUPPLY</h3></td>
            <td><code>1924</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.POWER_DEVICE_LED_DRIVER">
<td><h3 id="Appearance.POWER_DEVICE_LED_DRIVER" class="add-link hide-from-toc">POWER_DEVICE_LED_DRIVER</h3></td>
            <td><code>1925</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.POWER_DEVICE_FLUORESCENT_LAMP_GEAR">
<td><h3 id="Appearance.POWER_DEVICE_FLUORESCENT_LAMP_GEAR" class="add-link hide-from-toc">POWER_DEVICE_FLUORESCENT_LAMP_GEAR</h3></td>
            <td><code>1926</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.POWER_DEVICE_HID_LAMP_GEAR">
<td><h3 id="Appearance.POWER_DEVICE_HID_LAMP_GEAR" class="add-link hide-from-toc">POWER_DEVICE_HID_LAMP_GEAR</h3></td>
            <td><code>1927</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.POWER_DEVICE_CHARGE_CASE">
<td><h3 id="Appearance.POWER_DEVICE_CHARGE_CASE" class="add-link hide-from-toc">POWER_DEVICE_CHARGE_CASE</h3></td>
            <td><code>1928</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.POWER_DEVICE_POWER_BANK">
<td><h3 id="Appearance.POWER_DEVICE_POWER_BANK" class="add-link hide-from-toc">POWER_DEVICE_POWER_BANK</h3></td>
            <td><code>1929</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_SOURCE">
<td><h3 id="Appearance.LIGHT_SOURCE" class="add-link hide-from-toc">LIGHT_SOURCE</h3></td>
            <td><code>1984</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_SOURCE_INCANDESCENT_LIGHT_BULB">
<td><h3 id="Appearance.LIGHT_SOURCE_INCANDESCENT_LIGHT_BULB" class="add-link hide-from-toc">LIGHT_SOURCE_INCANDESCENT_LIGHT_BULB</h3></td>
            <td><code>1985</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_SOURCE_LED_LAMP">
<td><h3 id="Appearance.LIGHT_SOURCE_LED_LAMP" class="add-link hide-from-toc">LIGHT_SOURCE_LED_LAMP</h3></td>
            <td><code>1986</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_SOURCE_HID_LAMP">
<td><h3 id="Appearance.LIGHT_SOURCE_HID_LAMP" class="add-link hide-from-toc">LIGHT_SOURCE_HID_LAMP</h3></td>
            <td><code>1987</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_SOURCE_FLUORESCENT_LAMP">
<td><h3 id="Appearance.LIGHT_SOURCE_FLUORESCENT_LAMP" class="add-link hide-from-toc">LIGHT_SOURCE_FLUORESCENT_LAMP</h3></td>
            <td><code>1988</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_SOURCE_LED_ARRAY">
<td><h3 id="Appearance.LIGHT_SOURCE_LED_ARRAY" class="add-link hide-from-toc">LIGHT_SOURCE_LED_ARRAY</h3></td>
            <td><code>1989</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_SOURCE_MULTI_COLOR_LED_ARRAY">
<td><h3 id="Appearance.LIGHT_SOURCE_MULTI_COLOR_LED_ARRAY" class="add-link hide-from-toc">LIGHT_SOURCE_MULTI_COLOR_LED_ARRAY</h3></td>
            <td><code>1990</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_SOURCE_LOW_VOLTAGE_HALOGEN">
<td><h3 id="Appearance.LIGHT_SOURCE_LOW_VOLTAGE_HALOGEN" class="add-link hide-from-toc">LIGHT_SOURCE_LOW_VOLTAGE_HALOGEN</h3></td>
            <td><code>1991</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.LIGHT_SOURCE_ORGANIC_LIGHT_EMITTING_DIODE_OLED">
<td><h3 id="Appearance.LIGHT_SOURCE_ORGANIC_LIGHT_EMITTING_DIODE_OLED" class="add-link hide-from-toc">LIGHT_SOURCE_ORGANIC_LIGHT_EMITTING_DIODE_OLED</h3></td>
            <td><code>1992</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.WINDOW_COVERING">
<td><h3 id="Appearance.WINDOW_COVERING" class="add-link hide-from-toc">WINDOW_COVERING</h3></td>
            <td><code>2048</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.WINDOW_COVERING_WINDOW_SHADES">
<td><h3 id="Appearance.WINDOW_COVERING_WINDOW_SHADES" class="add-link hide-from-toc">WINDOW_COVERING_WINDOW_SHADES</h3></td>
            <td><code>2049</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.WINDOW_COVERING_WINDOW_BLINDS">
<td><h3 id="Appearance.WINDOW_COVERING_WINDOW_BLINDS" class="add-link hide-from-toc">WINDOW_COVERING_WINDOW_BLINDS</h3></td>
            <td><code>2050</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.WINDOW_COVERING_WINDOW_AWNING">
<td><h3 id="Appearance.WINDOW_COVERING_WINDOW_AWNING" class="add-link hide-from-toc">WINDOW_COVERING_WINDOW_AWNING</h3></td>
            <td><code>2051</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.WINDOW_COVERING_WINDOW_CURTAIN">
<td><h3 id="Appearance.WINDOW_COVERING_WINDOW_CURTAIN" class="add-link hide-from-toc">WINDOW_COVERING_WINDOW_CURTAIN</h3></td>
            <td><code>2052</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.WINDOW_COVERING_EXTERIOR_SHUTTER">
<td><h3 id="Appearance.WINDOW_COVERING_EXTERIOR_SHUTTER" class="add-link hide-from-toc">WINDOW_COVERING_EXTERIOR_SHUTTER</h3></td>
            <td><code>2053</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.WINDOW_COVERING_EXTERIOR_SCREEN">
<td><h3 id="Appearance.WINDOW_COVERING_EXTERIOR_SCREEN" class="add-link hide-from-toc">WINDOW_COVERING_EXTERIOR_SCREEN</h3></td>
            <td><code>2054</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AUDIO_SINK">
<td><h3 id="Appearance.AUDIO_SINK" class="add-link hide-from-toc">AUDIO_SINK</h3></td>
            <td><code>2112</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AUDIO_SINK_STANDALONE_SPEAKER">
<td><h3 id="Appearance.AUDIO_SINK_STANDALONE_SPEAKER" class="add-link hide-from-toc">AUDIO_SINK_STANDALONE_SPEAKER</h3></td>
            <td><code>2113</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AUDIO_SINK_SOUNDBAR">
<td><h3 id="Appearance.AUDIO_SINK_SOUNDBAR" class="add-link hide-from-toc">AUDIO_SINK_SOUNDBAR</h3></td>
            <td><code>2114</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AUDIO_SINK_BOOKSHELF_SPEAKER">
<td><h3 id="Appearance.AUDIO_SINK_BOOKSHELF_SPEAKER" class="add-link hide-from-toc">AUDIO_SINK_BOOKSHELF_SPEAKER</h3></td>
            <td><code>2115</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AUDIO_SINK_STANDMOUNTED_SPEAKER">
<td><h3 id="Appearance.AUDIO_SINK_STANDMOUNTED_SPEAKER" class="add-link hide-from-toc">AUDIO_SINK_STANDMOUNTED_SPEAKER</h3></td>
            <td><code>2116</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AUDIO_SINK_SPEAKERPHONE">
<td><h3 id="Appearance.AUDIO_SINK_SPEAKERPHONE" class="add-link hide-from-toc">AUDIO_SINK_SPEAKERPHONE</h3></td>
            <td><code>2117</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AUDIO_SOURCE">
<td><h3 id="Appearance.AUDIO_SOURCE" class="add-link hide-from-toc">AUDIO_SOURCE</h3></td>
            <td><code>2176</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AUDIO_SOURCE_MICROPHONE">
<td><h3 id="Appearance.AUDIO_SOURCE_MICROPHONE" class="add-link hide-from-toc">AUDIO_SOURCE_MICROPHONE</h3></td>
            <td><code>2177</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AUDIO_SOURCE_ALARM">
<td><h3 id="Appearance.AUDIO_SOURCE_ALARM" class="add-link hide-from-toc">AUDIO_SOURCE_ALARM</h3></td>
            <td><code>2178</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AUDIO_SOURCE_BELL">
<td><h3 id="Appearance.AUDIO_SOURCE_BELL" class="add-link hide-from-toc">AUDIO_SOURCE_BELL</h3></td>
            <td><code>2179</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AUDIO_SOURCE_HORN">
<td><h3 id="Appearance.AUDIO_SOURCE_HORN" class="add-link hide-from-toc">AUDIO_SOURCE_HORN</h3></td>
            <td><code>2180</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AUDIO_SOURCE_BROADCASTING_DEVICE">
<td><h3 id="Appearance.AUDIO_SOURCE_BROADCASTING_DEVICE" class="add-link hide-from-toc">AUDIO_SOURCE_BROADCASTING_DEVICE</h3></td>
            <td><code>2181</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AUDIO_SOURCE_SERVICE_DESK">
<td><h3 id="Appearance.AUDIO_SOURCE_SERVICE_DESK" class="add-link hide-from-toc">AUDIO_SOURCE_SERVICE_DESK</h3></td>
            <td><code>2182</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AUDIO_SOURCE_KIOSK">
<td><h3 id="Appearance.AUDIO_SOURCE_KIOSK" class="add-link hide-from-toc">AUDIO_SOURCE_KIOSK</h3></td>
            <td><code>2183</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AUDIO_SOURCE_BROADCASTING_ROOM">
<td><h3 id="Appearance.AUDIO_SOURCE_BROADCASTING_ROOM" class="add-link hide-from-toc">AUDIO_SOURCE_BROADCASTING_ROOM</h3></td>
            <td><code>2184</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AUDIO_SOURCE_AUDITORIUM">
<td><h3 id="Appearance.AUDIO_SOURCE_AUDITORIUM" class="add-link hide-from-toc">AUDIO_SOURCE_AUDITORIUM</h3></td>
            <td><code>2185</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_VEHICLE">
<td><h3 id="Appearance.MOTORIZED_VEHICLE" class="add-link hide-from-toc">MOTORIZED_VEHICLE</h3></td>
            <td><code>2240</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_VEHICLE_CAR">
<td><h3 id="Appearance.MOTORIZED_VEHICLE_CAR" class="add-link hide-from-toc">MOTORIZED_VEHICLE_CAR</h3></td>
            <td><code>2241</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_VEHICLE_LARGE_GOODS_VEHICLE">
<td><h3 id="Appearance.MOTORIZED_VEHICLE_LARGE_GOODS_VEHICLE" class="add-link hide-from-toc">MOTORIZED_VEHICLE_LARGE_GOODS_VEHICLE</h3></td>
            <td><code>2242</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_VEHICLE_2_WHEELED_VEHICLE">
<td><h3 id="Appearance.MOTORIZED_VEHICLE_2_WHEELED_VEHICLE" class="add-link hide-from-toc">MOTORIZED_VEHICLE_2_WHEELED_VEHICLE</h3></td>
            <td><code>2243</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_VEHICLE_MOTORBIKE">
<td><h3 id="Appearance.MOTORIZED_VEHICLE_MOTORBIKE" class="add-link hide-from-toc">MOTORIZED_VEHICLE_MOTORBIKE</h3></td>
            <td><code>2244</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_VEHICLE_SCOOTER">
<td><h3 id="Appearance.MOTORIZED_VEHICLE_SCOOTER" class="add-link hide-from-toc">MOTORIZED_VEHICLE_SCOOTER</h3></td>
            <td><code>2245</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_VEHICLE_MOPED">
<td><h3 id="Appearance.MOTORIZED_VEHICLE_MOPED" class="add-link hide-from-toc">MOTORIZED_VEHICLE_MOPED</h3></td>
            <td><code>2246</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_VEHICLE_3_WHEELED_VEHICLE">
<td><h3 id="Appearance.MOTORIZED_VEHICLE_3_WHEELED_VEHICLE" class="add-link hide-from-toc">MOTORIZED_VEHICLE_3_WHEELED_VEHICLE</h3></td>
            <td><code>2247</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_VEHICLE_LIGHT_VEHICLE">
<td><h3 id="Appearance.MOTORIZED_VEHICLE_LIGHT_VEHICLE" class="add-link hide-from-toc">MOTORIZED_VEHICLE_LIGHT_VEHICLE</h3></td>
            <td><code>2248</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_VEHICLE_QUAD_BIKE">
<td><h3 id="Appearance.MOTORIZED_VEHICLE_QUAD_BIKE" class="add-link hide-from-toc">MOTORIZED_VEHICLE_QUAD_BIKE</h3></td>
            <td><code>2249</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_VEHICLE_MINIBUS">
<td><h3 id="Appearance.MOTORIZED_VEHICLE_MINIBUS" class="add-link hide-from-toc">MOTORIZED_VEHICLE_MINIBUS</h3></td>
            <td><code>2250</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_VEHICLE_BUS">
<td><h3 id="Appearance.MOTORIZED_VEHICLE_BUS" class="add-link hide-from-toc">MOTORIZED_VEHICLE_BUS</h3></td>
            <td><code>2251</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_VEHICLE_TROLLEY">
<td><h3 id="Appearance.MOTORIZED_VEHICLE_TROLLEY" class="add-link hide-from-toc">MOTORIZED_VEHICLE_TROLLEY</h3></td>
            <td><code>2252</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_VEHICLE_AGRICULTURAL_VEHICLE">
<td><h3 id="Appearance.MOTORIZED_VEHICLE_AGRICULTURAL_VEHICLE" class="add-link hide-from-toc">MOTORIZED_VEHICLE_AGRICULTURAL_VEHICLE</h3></td>
            <td><code>2253</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_VEHICLE_CAMPER_CARAVAN">
<td><h3 id="Appearance.MOTORIZED_VEHICLE_CAMPER_CARAVAN" class="add-link hide-from-toc">MOTORIZED_VEHICLE_CAMPER_CARAVAN</h3></td>
            <td><code>2254</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MOTORIZED_VEHICLE_RECREATIONAL_VEHICLE_MOTOR_HOME">
<td><h3 id="Appearance.MOTORIZED_VEHICLE_RECREATIONAL_VEHICLE_MOTOR_HOME" class="add-link hide-from-toc">MOTORIZED_VEHICLE_RECREATIONAL_VEHICLE_MOTOR_HOME</h3></td>
            <td><code>2255</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.DOMESTIC_APPLIANCE">
<td><h3 id="Appearance.DOMESTIC_APPLIANCE" class="add-link hide-from-toc">DOMESTIC_APPLIANCE</h3></td>
            <td><code>2304</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.DOMESTIC_APPLIANCE_REFRIGERATOR">
<td><h3 id="Appearance.DOMESTIC_APPLIANCE_REFRIGERATOR" class="add-link hide-from-toc">DOMESTIC_APPLIANCE_REFRIGERATOR</h3></td>
            <td><code>2305</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.DOMESTIC_APPLIANCE_FREEZER">
<td><h3 id="Appearance.DOMESTIC_APPLIANCE_FREEZER" class="add-link hide-from-toc">DOMESTIC_APPLIANCE_FREEZER</h3></td>
            <td><code>2306</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.DOMESTIC_APPLIANCE_OVEN">
<td><h3 id="Appearance.DOMESTIC_APPLIANCE_OVEN" class="add-link hide-from-toc">DOMESTIC_APPLIANCE_OVEN</h3></td>
            <td><code>2307</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.DOMESTIC_APPLIANCE_MICROWAVE">
<td><h3 id="Appearance.DOMESTIC_APPLIANCE_MICROWAVE" class="add-link hide-from-toc">DOMESTIC_APPLIANCE_MICROWAVE</h3></td>
            <td><code>2308</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.DOMESTIC_APPLIANCE_TOASTER">
<td><h3 id="Appearance.DOMESTIC_APPLIANCE_TOASTER" class="add-link hide-from-toc">DOMESTIC_APPLIANCE_TOASTER</h3></td>
            <td><code>2309</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.DOMESTIC_APPLIANCE_WASHING_MACHINE">
<td><h3 id="Appearance.DOMESTIC_APPLIANCE_WASHING_MACHINE" class="add-link hide-from-toc">DOMESTIC_APPLIANCE_WASHING_MACHINE</h3></td>
            <td><code>2310</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.DOMESTIC_APPLIANCE_DRYER">
<td><h3 id="Appearance.DOMESTIC_APPLIANCE_DRYER" class="add-link hide-from-toc">DOMESTIC_APPLIANCE_DRYER</h3></td>
            <td><code>2311</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.DOMESTIC_APPLIANCE_COFFEE_MAKER">
<td><h3 id="Appearance.DOMESTIC_APPLIANCE_COFFEE_MAKER" class="add-link hide-from-toc">DOMESTIC_APPLIANCE_COFFEE_MAKER</h3></td>
            <td><code>2312</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.DOMESTIC_APPLIANCE_CLOTHES_IRON">
<td><h3 id="Appearance.DOMESTIC_APPLIANCE_CLOTHES_IRON" class="add-link hide-from-toc">DOMESTIC_APPLIANCE_CLOTHES_IRON</h3></td>
            <td><code>2313</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.DOMESTIC_APPLIANCE_CURLING_IRON">
<td><h3 id="Appearance.DOMESTIC_APPLIANCE_CURLING_IRON" class="add-link hide-from-toc">DOMESTIC_APPLIANCE_CURLING_IRON</h3></td>
            <td><code>2314</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.DOMESTIC_APPLIANCE_HAIR_DRYER">
<td><h3 id="Appearance.DOMESTIC_APPLIANCE_HAIR_DRYER" class="add-link hide-from-toc">DOMESTIC_APPLIANCE_HAIR_DRYER</h3></td>
            <td><code>2315</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.DOMESTIC_APPLIANCE_VACUUM_CLEANER">
<td><h3 id="Appearance.DOMESTIC_APPLIANCE_VACUUM_CLEANER" class="add-link hide-from-toc">DOMESTIC_APPLIANCE_VACUUM_CLEANER</h3></td>
            <td><code>2316</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.DOMESTIC_APPLIANCE_ROBOTIC_VACUUM_CLEANER">
<td><h3 id="Appearance.DOMESTIC_APPLIANCE_ROBOTIC_VACUUM_CLEANER" class="add-link hide-from-toc">DOMESTIC_APPLIANCE_ROBOTIC_VACUUM_CLEANER</h3></td>
            <td><code>2317</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.DOMESTIC_APPLIANCE_RICE_COOKER">
<td><h3 id="Appearance.DOMESTIC_APPLIANCE_RICE_COOKER" class="add-link hide-from-toc">DOMESTIC_APPLIANCE_RICE_COOKER</h3></td>
            <td><code>2318</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.DOMESTIC_APPLIANCE_CLOTHES_STEAMER">
<td><h3 id="Appearance.DOMESTIC_APPLIANCE_CLOTHES_STEAMER" class="add-link hide-from-toc">DOMESTIC_APPLIANCE_CLOTHES_STEAMER</h3></td>
            <td><code>2319</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.WEARABLE_AUDIO_DEVICE">
<td><h3 id="Appearance.WEARABLE_AUDIO_DEVICE" class="add-link hide-from-toc">WEARABLE_AUDIO_DEVICE</h3></td>
            <td><code>2368</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.WEARABLE_AUDIO_DEVICE_EARBUD">
<td><h3 id="Appearance.WEARABLE_AUDIO_DEVICE_EARBUD" class="add-link hide-from-toc">WEARABLE_AUDIO_DEVICE_EARBUD</h3></td>
            <td><code>2369</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.WEARABLE_AUDIO_DEVICE_HEADSET">
<td><h3 id="Appearance.WEARABLE_AUDIO_DEVICE_HEADSET" class="add-link hide-from-toc">WEARABLE_AUDIO_DEVICE_HEADSET</h3></td>
            <td><code>2370</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.WEARABLE_AUDIO_DEVICE_HEADPHONES">
<td><h3 id="Appearance.WEARABLE_AUDIO_DEVICE_HEADPHONES" class="add-link hide-from-toc">WEARABLE_AUDIO_DEVICE_HEADPHONES</h3></td>
            <td><code>2371</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.WEARABLE_AUDIO_DEVICE_NECK_BAND">
<td><h3 id="Appearance.WEARABLE_AUDIO_DEVICE_NECK_BAND" class="add-link hide-from-toc">WEARABLE_AUDIO_DEVICE_NECK_BAND</h3></td>
            <td><code>2372</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.WEARABLE_AUDIO_DEVICE_LEFT_EARBUD">
<td><h3 id="Appearance.WEARABLE_AUDIO_DEVICE_LEFT_EARBUD" class="add-link hide-from-toc">WEARABLE_AUDIO_DEVICE_LEFT_EARBUD</h3></td>
            <td><code>2373</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.WEARABLE_AUDIO_DEVICE_RIGHT_EARBUD">
<td><h3 id="Appearance.WEARABLE_AUDIO_DEVICE_RIGHT_EARBUD" class="add-link hide-from-toc">WEARABLE_AUDIO_DEVICE_RIGHT_EARBUD</h3></td>
            <td><code>2374</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AIRCRAFT">
<td><h3 id="Appearance.AIRCRAFT" class="add-link hide-from-toc">AIRCRAFT</h3></td>
            <td><code>2432</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AIRCRAFT_LIGHT">
<td><h3 id="Appearance.AIRCRAFT_LIGHT" class="add-link hide-from-toc">AIRCRAFT_LIGHT</h3></td>
            <td><code>2433</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AIRCRAFT_MICROLIGHT">
<td><h3 id="Appearance.AIRCRAFT_MICROLIGHT" class="add-link hide-from-toc">AIRCRAFT_MICROLIGHT</h3></td>
            <td><code>2434</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AIRCRAFT_PARAGLIDER">
<td><h3 id="Appearance.AIRCRAFT_PARAGLIDER" class="add-link hide-from-toc">AIRCRAFT_PARAGLIDER</h3></td>
            <td><code>2435</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AIRCRAFT_LARGE_PASSENGER">
<td><h3 id="Appearance.AIRCRAFT_LARGE_PASSENGER" class="add-link hide-from-toc">AIRCRAFT_LARGE_PASSENGER</h3></td>
            <td><code>2436</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AV_EQUIPMENT">
<td><h3 id="Appearance.AV_EQUIPMENT" class="add-link hide-from-toc">AV_EQUIPMENT</h3></td>
            <td><code>2496</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AV_EQUIPMENT_AMPLIFIER">
<td><h3 id="Appearance.AV_EQUIPMENT_AMPLIFIER" class="add-link hide-from-toc">AV_EQUIPMENT_AMPLIFIER</h3></td>
            <td><code>2497</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AV_EQUIPMENT_RECEIVER">
<td><h3 id="Appearance.AV_EQUIPMENT_RECEIVER" class="add-link hide-from-toc">AV_EQUIPMENT_RECEIVER</h3></td>
            <td><code>2498</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AV_EQUIPMENT_RADIO">
<td><h3 id="Appearance.AV_EQUIPMENT_RADIO" class="add-link hide-from-toc">AV_EQUIPMENT_RADIO</h3></td>
            <td><code>2499</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AV_EQUIPMENT_TUNER">
<td><h3 id="Appearance.AV_EQUIPMENT_TUNER" class="add-link hide-from-toc">AV_EQUIPMENT_TUNER</h3></td>
            <td><code>2500</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AV_EQUIPMENT_TURNTABLE">
<td><h3 id="Appearance.AV_EQUIPMENT_TURNTABLE" class="add-link hide-from-toc">AV_EQUIPMENT_TURNTABLE</h3></td>
            <td><code>2501</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AV_EQUIPMENT_CD_PLAYER">
<td><h3 id="Appearance.AV_EQUIPMENT_CD_PLAYER" class="add-link hide-from-toc">AV_EQUIPMENT_CD_PLAYER</h3></td>
            <td><code>2502</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AV_EQUIPMENT_DVD_PLAYER">
<td><h3 id="Appearance.AV_EQUIPMENT_DVD_PLAYER" class="add-link hide-from-toc">AV_EQUIPMENT_DVD_PLAYER</h3></td>
            <td><code>2503</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AV_EQUIPMENT_BLURAY_PLAYER">
<td><h3 id="Appearance.AV_EQUIPMENT_BLURAY_PLAYER" class="add-link hide-from-toc">AV_EQUIPMENT_BLURAY_PLAYER</h3></td>
            <td><code>2504</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AV_EQUIPMENT_OPTICAL_DISC_PLAYER">
<td><h3 id="Appearance.AV_EQUIPMENT_OPTICAL_DISC_PLAYER" class="add-link hide-from-toc">AV_EQUIPMENT_OPTICAL_DISC_PLAYER</h3></td>
            <td><code>2505</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.AV_EQUIPMENT_SET_TOP_BOX">
<td><h3 id="Appearance.AV_EQUIPMENT_SET_TOP_BOX" class="add-link hide-from-toc">AV_EQUIPMENT_SET_TOP_BOX</h3></td>
            <td><code>2506</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.DISPLAY_EQUIPMENT">
<td><h3 id="Appearance.DISPLAY_EQUIPMENT" class="add-link hide-from-toc">DISPLAY_EQUIPMENT</h3></td>
            <td><code>2560</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.DISPLAY_EQUIPMENT_TELEVISION">
<td><h3 id="Appearance.DISPLAY_EQUIPMENT_TELEVISION" class="add-link hide-from-toc">DISPLAY_EQUIPMENT_TELEVISION</h3></td>
            <td><code>2561</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.DISPLAY_EQUIPMENT_MONITOR">
<td><h3 id="Appearance.DISPLAY_EQUIPMENT_MONITOR" class="add-link hide-from-toc">DISPLAY_EQUIPMENT_MONITOR</h3></td>
            <td><code>2562</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.DISPLAY_EQUIPMENT_PROJECTOR">
<td><h3 id="Appearance.DISPLAY_EQUIPMENT_PROJECTOR" class="add-link hide-from-toc">DISPLAY_EQUIPMENT_PROJECTOR</h3></td>
            <td><code>2563</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HEARING_AID">
<td><h3 id="Appearance.HEARING_AID" class="add-link hide-from-toc">HEARING_AID</h3></td>
            <td><code>2624</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HEARING_AID_IN_EAR">
<td><h3 id="Appearance.HEARING_AID_IN_EAR" class="add-link hide-from-toc">HEARING_AID_IN_EAR</h3></td>
            <td><code>2625</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HEARING_AID_BEHIND_EAR">
<td><h3 id="Appearance.HEARING_AID_BEHIND_EAR" class="add-link hide-from-toc">HEARING_AID_BEHIND_EAR</h3></td>
            <td><code>2626</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.HEARING_AID_COCHLEAR_IMPLANT">
<td><h3 id="Appearance.HEARING_AID_COCHLEAR_IMPLANT" class="add-link hide-from-toc">HEARING_AID_COCHLEAR_IMPLANT</h3></td>
            <td><code>2627</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.GAMING">
<td><h3 id="Appearance.GAMING" class="add-link hide-from-toc">GAMING</h3></td>
            <td><code>2688</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.GAMING_HOME_VIDEO_GAME_CONSOLE">
<td><h3 id="Appearance.GAMING_HOME_VIDEO_GAME_CONSOLE" class="add-link hide-from-toc">GAMING_HOME_VIDEO_GAME_CONSOLE</h3></td>
            <td><code>2689</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.GAMING_PORTABLE_HANDHELD_CONSOLE">
<td><h3 id="Appearance.GAMING_PORTABLE_HANDHELD_CONSOLE" class="add-link hide-from-toc">GAMING_PORTABLE_HANDHELD_CONSOLE</h3></td>
            <td><code>2690</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SIGNAGE">
<td><h3 id="Appearance.SIGNAGE" class="add-link hide-from-toc">SIGNAGE</h3></td>
            <td><code>2752</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SIGNAGE_DIGITAL">
<td><h3 id="Appearance.SIGNAGE_DIGITAL" class="add-link hide-from-toc">SIGNAGE_DIGITAL</h3></td>
            <td><code>2753</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SIGNAGE_ELECTRONIC_LABEL">
<td><h3 id="Appearance.SIGNAGE_ELECTRONIC_LABEL" class="add-link hide-from-toc">SIGNAGE_ELECTRONIC_LABEL</h3></td>
            <td><code>2754</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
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
        <tr id="Appearance.INSULIN_PUMP">
<td><h3 id="Appearance.INSULIN_PUMP" class="add-link hide-from-toc">INSULIN_PUMP</h3></td>
            <td><code>3392</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.INSULIN_PUMP_DURABLE_PUMP">
<td><h3 id="Appearance.INSULIN_PUMP_DURABLE_PUMP" class="add-link hide-from-toc">INSULIN_PUMP_DURABLE_PUMP</h3></td>
            <td><code>3393</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.INSULIN_PUMP_PATCH_PUMP">
<td><h3 id="Appearance.INSULIN_PUMP_PATCH_PUMP" class="add-link hide-from-toc">INSULIN_PUMP_PATCH_PUMP</h3></td>
            <td><code>3396</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.INSULIN_PUMP_INSULIN_PEN">
<td><h3 id="Appearance.INSULIN_PUMP_INSULIN_PEN" class="add-link hide-from-toc">INSULIN_PUMP_INSULIN_PEN</h3></td>
            <td><code>3400</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.MEDICATION_DELIVERY">
<td><h3 id="Appearance.MEDICATION_DELIVERY" class="add-link hide-from-toc">MEDICATION_DELIVERY</h3></td>
            <td><code>3456</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SPIROMETER">
<td><h3 id="Appearance.SPIROMETER" class="add-link hide-from-toc">SPIROMETER</h3></td>
            <td><code>3520</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.SPIROMETER_HANDHELD">
<td><h3 id="Appearance.SPIROMETER_HANDHELD" class="add-link hide-from-toc">SPIROMETER_HANDHELD</h3></td>
            <td><code>3521</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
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
        <tr id="Appearance.INDUSTRIAL_MEASUREMENT_DEVICE">
<td><h3 id="Appearance.INDUSTRIAL_MEASUREMENT_DEVICE" class="add-link hide-from-toc">INDUSTRIAL_MEASUREMENT_DEVICE</h3></td>
            <td><code>5248</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.INDUSTRIAL_MEASUREMENT_DEVICE_TORQUE_TESTING_DEVICE">
<td><h3 id="Appearance.INDUSTRIAL_MEASUREMENT_DEVICE_TORQUE_TESTING_DEVICE" class="add-link hide-from-toc">INDUSTRIAL_MEASUREMENT_DEVICE_TORQUE_TESTING_DEVICE</h3></td>
            <td><code>5249</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.INDUSTRIAL_MEASUREMENT_DEVICE_CALIPER">
<td><h3 id="Appearance.INDUSTRIAL_MEASUREMENT_DEVICE_CALIPER" class="add-link hide-from-toc">INDUSTRIAL_MEASUREMENT_DEVICE_CALIPER</h3></td>
            <td><code>5250</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.INDUSTRIAL_MEASUREMENT_DEVICE_DIAL_INDICATOR">
<td><h3 id="Appearance.INDUSTRIAL_MEASUREMENT_DEVICE_DIAL_INDICATOR" class="add-link hide-from-toc">INDUSTRIAL_MEASUREMENT_DEVICE_DIAL_INDICATOR</h3></td>
            <td><code>5251</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.INDUSTRIAL_MEASUREMENT_DEVICE_MICROMETER">
<td><h3 id="Appearance.INDUSTRIAL_MEASUREMENT_DEVICE_MICROMETER" class="add-link hide-from-toc">INDUSTRIAL_MEASUREMENT_DEVICE_MICROMETER</h3></td>
            <td><code>5252</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.INDUSTRIAL_MEASUREMENT_DEVICE_HEIGHT_GAUGE">
<td><h3 id="Appearance.INDUSTRIAL_MEASUREMENT_DEVICE_HEIGHT_GAUGE" class="add-link hide-from-toc">INDUSTRIAL_MEASUREMENT_DEVICE_HEIGHT_GAUGE</h3></td>
            <td><code>5253</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.INDUSTRIAL_MEASUREMENT_DEVICE_FORCE_GAUGE">
<td><h3 id="Appearance.INDUSTRIAL_MEASUREMENT_DEVICE_FORCE_GAUGE" class="add-link hide-from-toc">INDUSTRIAL_MEASUREMENT_DEVICE_FORCE_GAUGE</h3></td>
            <td><code>5254</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.INDUSTRIAL_TOOLS">
<td><h3 id="Appearance.INDUSTRIAL_TOOLS" class="add-link hide-from-toc">INDUSTRIAL_TOOLS</h3></td>
            <td><code>5312</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.INDUSTRIAL_TOOLS_MACHINE_TOOL_HOLDER">
<td><h3 id="Appearance.INDUSTRIAL_TOOLS_MACHINE_TOOL_HOLDER" class="add-link hide-from-toc">INDUSTRIAL_TOOLS_MACHINE_TOOL_HOLDER</h3></td>
            <td><code>5313</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.INDUSTRIAL_TOOLS_GENERIC_CLAMPING_DEVICE">
<td><h3 id="Appearance.INDUSTRIAL_TOOLS_GENERIC_CLAMPING_DEVICE" class="add-link hide-from-toc">INDUSTRIAL_TOOLS_GENERIC_CLAMPING_DEVICE</h3></td>
            <td><code>5314</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.INDUSTRIAL_TOOLS_CLAMPING_JAWS_JAW_CHUCK">
<td><h3 id="Appearance.INDUSTRIAL_TOOLS_CLAMPING_JAWS_JAW_CHUCK" class="add-link hide-from-toc">INDUSTRIAL_TOOLS_CLAMPING_JAWS_JAW_CHUCK</h3></td>
            <td><code>5315</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.INDUSTRIAL_TOOLS_CLAMPING_COLLET_CHUCK">
<td><h3 id="Appearance.INDUSTRIAL_TOOLS_CLAMPING_COLLET_CHUCK" class="add-link hide-from-toc">INDUSTRIAL_TOOLS_CLAMPING_COLLET_CHUCK</h3></td>
            <td><code>5316</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.INDUSTRIAL_TOOLS_CLAMPING_MANDREL">
<td><h3 id="Appearance.INDUSTRIAL_TOOLS_CLAMPING_MANDREL" class="add-link hide-from-toc">INDUSTRIAL_TOOLS_CLAMPING_MANDREL</h3></td>
            <td><code>5317</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.INDUSTRIAL_TOOLS_VISE">
<td><h3 id="Appearance.INDUSTRIAL_TOOLS_VISE" class="add-link hide-from-toc">INDUSTRIAL_TOOLS_VISE</h3></td>
            <td><code>5318</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.INDUSTRIAL_TOOLS_ZERO_POINT_CLAMPING_SYSTEM">
<td><h3 id="Appearance.INDUSTRIAL_TOOLS_ZERO_POINT_CLAMPING_SYSTEM" class="add-link hide-from-toc">INDUSTRIAL_TOOLS_ZERO_POINT_CLAMPING_SYSTEM</h3></td>
            <td><code>5319</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.INDUSTRIAL_TOOLS_TORQUE_WRENCH">
<td><h3 id="Appearance.INDUSTRIAL_TOOLS_TORQUE_WRENCH" class="add-link hide-from-toc">INDUSTRIAL_TOOLS_TORQUE_WRENCH</h3></td>
            <td><code>5320</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.INDUSTRIAL_TOOLS_TORQUE_SCREWDRIVER">
<td><h3 id="Appearance.INDUSTRIAL_TOOLS_TORQUE_SCREWDRIVER" class="add-link hide-from-toc">INDUSTRIAL_TOOLS_TORQUE_SCREWDRIVER</h3></td>
            <td><code>5321</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE">
<td><h3 id="Appearance.COOKWARE_DEVICE" class="add-link hide-from-toc">COOKWARE_DEVICE</h3></td>
            <td><code>5376</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE_POT_AND_JUGS">
<td><h3 id="Appearance.COOKWARE_DEVICE_POT_AND_JUGS" class="add-link hide-from-toc">COOKWARE_DEVICE_POT_AND_JUGS</h3></td>
            <td><code>5377</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE_PRESSURE_COOKER">
<td><h3 id="Appearance.COOKWARE_DEVICE_PRESSURE_COOKER" class="add-link hide-from-toc">COOKWARE_DEVICE_PRESSURE_COOKER</h3></td>
            <td><code>5378</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE_SLOW_COOKER">
<td><h3 id="Appearance.COOKWARE_DEVICE_SLOW_COOKER" class="add-link hide-from-toc">COOKWARE_DEVICE_SLOW_COOKER</h3></td>
            <td><code>5379</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE_STEAM_COOKER">
<td><h3 id="Appearance.COOKWARE_DEVICE_STEAM_COOKER" class="add-link hide-from-toc">COOKWARE_DEVICE_STEAM_COOKER</h3></td>
            <td><code>5380</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE_SAUCEPAN">
<td><h3 id="Appearance.COOKWARE_DEVICE_SAUCEPAN" class="add-link hide-from-toc">COOKWARE_DEVICE_SAUCEPAN</h3></td>
            <td><code>5381</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE_FRYING_PAN">
<td><h3 id="Appearance.COOKWARE_DEVICE_FRYING_PAN" class="add-link hide-from-toc">COOKWARE_DEVICE_FRYING_PAN</h3></td>
            <td><code>5382</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE_CASSEROLE">
<td><h3 id="Appearance.COOKWARE_DEVICE_CASSEROLE" class="add-link hide-from-toc">COOKWARE_DEVICE_CASSEROLE</h3></td>
            <td><code>5383</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE_DUTCH_OVEN">
<td><h3 id="Appearance.COOKWARE_DEVICE_DUTCH_OVEN" class="add-link hide-from-toc">COOKWARE_DEVICE_DUTCH_OVEN</h3></td>
            <td><code>5384</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE_GRILL_PAN_RACLETTE_GRILL_GRIDDLE_PAN">
<td><h3 id="Appearance.COOKWARE_DEVICE_GRILL_PAN_RACLETTE_GRILL_GRIDDLE_PAN" class="add-link hide-from-toc">COOKWARE_DEVICE_GRILL_PAN_RACLETTE_GRILL_GRIDDLE_PAN</h3></td>
            <td><code>5385</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE_BRAISING_PAN">
<td><h3 id="Appearance.COOKWARE_DEVICE_BRAISING_PAN" class="add-link hide-from-toc">COOKWARE_DEVICE_BRAISING_PAN</h3></td>
            <td><code>5386</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE_WOK_PAN">
<td><h3 id="Appearance.COOKWARE_DEVICE_WOK_PAN" class="add-link hide-from-toc">COOKWARE_DEVICE_WOK_PAN</h3></td>
            <td><code>5387</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE_PAELLA_PAN">
<td><h3 id="Appearance.COOKWARE_DEVICE_PAELLA_PAN" class="add-link hide-from-toc">COOKWARE_DEVICE_PAELLA_PAN</h3></td>
            <td><code>5388</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE_CREPE_PAN">
<td><h3 id="Appearance.COOKWARE_DEVICE_CREPE_PAN" class="add-link hide-from-toc">COOKWARE_DEVICE_CREPE_PAN</h3></td>
            <td><code>5389</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE_TAGINE">
<td><h3 id="Appearance.COOKWARE_DEVICE_TAGINE" class="add-link hide-from-toc">COOKWARE_DEVICE_TAGINE</h3></td>
            <td><code>5390</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE_FONDUE">
<td><h3 id="Appearance.COOKWARE_DEVICE_FONDUE" class="add-link hide-from-toc">COOKWARE_DEVICE_FONDUE</h3></td>
            <td><code>5391</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE_LID">
<td><h3 id="Appearance.COOKWARE_DEVICE_LID" class="add-link hide-from-toc">COOKWARE_DEVICE_LID</h3></td>
            <td><code>5392</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE_WIRED_PROBE">
<td><h3 id="Appearance.COOKWARE_DEVICE_WIRED_PROBE" class="add-link hide-from-toc">COOKWARE_DEVICE_WIRED_PROBE</h3></td>
            <td><code>5393</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE_WIRELESS_PROBE">
<td><h3 id="Appearance.COOKWARE_DEVICE_WIRELESS_PROBE" class="add-link hide-from-toc">COOKWARE_DEVICE_WIRELESS_PROBE</h3></td>
            <td><code>5394</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE_BAKING_MOLDS">
<td><h3 id="Appearance.COOKWARE_DEVICE_BAKING_MOLDS" class="add-link hide-from-toc">COOKWARE_DEVICE_BAKING_MOLDS</h3></td>
            <td><code>5395</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Appearance.COOKWARE_DEVICE_BAKING_TRAY">
<td><h3 id="Appearance.COOKWARE_DEVICE_BAKING_TRAY" class="add-link hide-from-toc">COOKWARE_DEVICE_BAKING_TRAY</h3></td>
            <td><code>5396</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
</table>

### AppearanceCategory [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AppearanceCategory data-text="AppearanceCategory"}
Type: <code>uint16</code>

*Defined in [fuchsia.bluetooth/appearance.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/appearance.fidl;l=664)*
<p>Unshifted 10-bit Bluetooth SIG Appearance category values (bits 15-6 of <a class='link' href='#Appearance'>Appearance</a>).
See the Bluetooth SIG Assigned Numbers document:
https://www.bluetooth.com/specifications/assigned-numbers/
This enum is flexible as newer devices may use categories added in future versions of the
Assigned Numbers document.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AppearanceCategory.UNKNOWN">
<td><h3 id="AppearanceCategory.UNKNOWN" class="add-link hide-from-toc">UNKNOWN</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.PHONE">
<td><h3 id="AppearanceCategory.PHONE" class="add-link hide-from-toc">PHONE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.COMPUTER">
<td><h3 id="AppearanceCategory.COMPUTER" class="add-link hide-from-toc">COMPUTER</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.WATCH">
<td><h3 id="AppearanceCategory.WATCH" class="add-link hide-from-toc">WATCH</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.CLOCK">
<td><h3 id="AppearanceCategory.CLOCK" class="add-link hide-from-toc">CLOCK</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.DISPLAY">
<td><h3 id="AppearanceCategory.DISPLAY" class="add-link hide-from-toc">DISPLAY</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.REMOTE_CONTROL">
<td><h3 id="AppearanceCategory.REMOTE_CONTROL" class="add-link hide-from-toc">REMOTE_CONTROL</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.EYE_GLASSES">
<td><h3 id="AppearanceCategory.EYE_GLASSES" class="add-link hide-from-toc">EYE_GLASSES</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.TAG">
<td><h3 id="AppearanceCategory.TAG" class="add-link hide-from-toc">TAG</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.KEYRING">
<td><h3 id="AppearanceCategory.KEYRING" class="add-link hide-from-toc">KEYRING</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.MEDIA_PLAYER">
<td><h3 id="AppearanceCategory.MEDIA_PLAYER" class="add-link hide-from-toc">MEDIA_PLAYER</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.BARCODE_SCANNER">
<td><h3 id="AppearanceCategory.BARCODE_SCANNER" class="add-link hide-from-toc">BARCODE_SCANNER</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.THERMOMETER">
<td><h3 id="AppearanceCategory.THERMOMETER" class="add-link hide-from-toc">THERMOMETER</h3></td>
            <td><code>12</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.HEART_RATE_SENSOR">
<td><h3 id="AppearanceCategory.HEART_RATE_SENSOR" class="add-link hide-from-toc">HEART_RATE_SENSOR</h3></td>
            <td><code>13</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.BLOOD_PRESSURE">
<td><h3 id="AppearanceCategory.BLOOD_PRESSURE" class="add-link hide-from-toc">BLOOD_PRESSURE</h3></td>
            <td><code>14</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.HID">
<td><h3 id="AppearanceCategory.HID" class="add-link hide-from-toc">HID</h3></td>
            <td><code>15</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.GLUCOSE_METER">
<td><h3 id="AppearanceCategory.GLUCOSE_METER" class="add-link hide-from-toc">GLUCOSE_METER</h3></td>
            <td><code>16</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.RUNNING_WALKING_SENSOR">
<td><h3 id="AppearanceCategory.RUNNING_WALKING_SENSOR" class="add-link hide-from-toc">RUNNING_WALKING_SENSOR</h3></td>
            <td><code>17</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.CYCLING">
<td><h3 id="AppearanceCategory.CYCLING" class="add-link hide-from-toc">CYCLING</h3></td>
            <td><code>18</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.CONTROL_DEVICE">
<td><h3 id="AppearanceCategory.CONTROL_DEVICE" class="add-link hide-from-toc">CONTROL_DEVICE</h3></td>
            <td><code>19</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.NETWORK_DEVICE">
<td><h3 id="AppearanceCategory.NETWORK_DEVICE" class="add-link hide-from-toc">NETWORK_DEVICE</h3></td>
            <td><code>20</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.SENSOR">
<td><h3 id="AppearanceCategory.SENSOR" class="add-link hide-from-toc">SENSOR</h3></td>
            <td><code>21</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.LIGHT_FIXTURES">
<td><h3 id="AppearanceCategory.LIGHT_FIXTURES" class="add-link hide-from-toc">LIGHT_FIXTURES</h3></td>
            <td><code>22</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.FAN">
<td><h3 id="AppearanceCategory.FAN" class="add-link hide-from-toc">FAN</h3></td>
            <td><code>23</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.HVAC">
<td><h3 id="AppearanceCategory.HVAC" class="add-link hide-from-toc">HVAC</h3></td>
            <td><code>24</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.AIR_CONDITIONING">
<td><h3 id="AppearanceCategory.AIR_CONDITIONING" class="add-link hide-from-toc">AIR_CONDITIONING</h3></td>
            <td><code>25</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.HUMIDIFIER">
<td><h3 id="AppearanceCategory.HUMIDIFIER" class="add-link hide-from-toc">HUMIDIFIER</h3></td>
            <td><code>26</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.HEATING">
<td><h3 id="AppearanceCategory.HEATING" class="add-link hide-from-toc">HEATING</h3></td>
            <td><code>27</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.ACCESS_CONTROL">
<td><h3 id="AppearanceCategory.ACCESS_CONTROL" class="add-link hide-from-toc">ACCESS_CONTROL</h3></td>
            <td><code>28</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.MOTORIZED_DEVICE">
<td><h3 id="AppearanceCategory.MOTORIZED_DEVICE" class="add-link hide-from-toc">MOTORIZED_DEVICE</h3></td>
            <td><code>29</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.POWER_DEVICE">
<td><h3 id="AppearanceCategory.POWER_DEVICE" class="add-link hide-from-toc">POWER_DEVICE</h3></td>
            <td><code>30</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.LIGHT_SOURCE">
<td><h3 id="AppearanceCategory.LIGHT_SOURCE" class="add-link hide-from-toc">LIGHT_SOURCE</h3></td>
            <td><code>31</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.WINDOW_COVERING">
<td><h3 id="AppearanceCategory.WINDOW_COVERING" class="add-link hide-from-toc">WINDOW_COVERING</h3></td>
            <td><code>32</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.AUDIO_SINK">
<td><h3 id="AppearanceCategory.AUDIO_SINK" class="add-link hide-from-toc">AUDIO_SINK</h3></td>
            <td><code>33</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.AUDIO_SOURCE">
<td><h3 id="AppearanceCategory.AUDIO_SOURCE" class="add-link hide-from-toc">AUDIO_SOURCE</h3></td>
            <td><code>34</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.MOTORIZED_VEHICLE">
<td><h3 id="AppearanceCategory.MOTORIZED_VEHICLE" class="add-link hide-from-toc">MOTORIZED_VEHICLE</h3></td>
            <td><code>35</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.DOMESTIC_APPLIANCE">
<td><h3 id="AppearanceCategory.DOMESTIC_APPLIANCE" class="add-link hide-from-toc">DOMESTIC_APPLIANCE</h3></td>
            <td><code>36</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.WEARABLE_AUDIO_DEVICE">
<td><h3 id="AppearanceCategory.WEARABLE_AUDIO_DEVICE" class="add-link hide-from-toc">WEARABLE_AUDIO_DEVICE</h3></td>
            <td><code>37</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.AIRCRAFT">
<td><h3 id="AppearanceCategory.AIRCRAFT" class="add-link hide-from-toc">AIRCRAFT</h3></td>
            <td><code>38</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.AV_EQUIPMENT">
<td><h3 id="AppearanceCategory.AV_EQUIPMENT" class="add-link hide-from-toc">AV_EQUIPMENT</h3></td>
            <td><code>39</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.DISPLAY_EQUIPMENT">
<td><h3 id="AppearanceCategory.DISPLAY_EQUIPMENT" class="add-link hide-from-toc">DISPLAY_EQUIPMENT</h3></td>
            <td><code>40</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.HEARING_AID">
<td><h3 id="AppearanceCategory.HEARING_AID" class="add-link hide-from-toc">HEARING_AID</h3></td>
            <td><code>41</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.GAMING">
<td><h3 id="AppearanceCategory.GAMING" class="add-link hide-from-toc">GAMING</h3></td>
            <td><code>42</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.SIGNAGE">
<td><h3 id="AppearanceCategory.SIGNAGE" class="add-link hide-from-toc">SIGNAGE</h3></td>
            <td><code>43</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.PULSE_OXIMETER">
<td><h3 id="AppearanceCategory.PULSE_OXIMETER" class="add-link hide-from-toc">PULSE_OXIMETER</h3></td>
            <td><code>49</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.WEIGHT_SCALE">
<td><h3 id="AppearanceCategory.WEIGHT_SCALE" class="add-link hide-from-toc">WEIGHT_SCALE</h3></td>
            <td><code>50</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.PERSONAL_MOBILITY">
<td><h3 id="AppearanceCategory.PERSONAL_MOBILITY" class="add-link hide-from-toc">PERSONAL_MOBILITY</h3></td>
            <td><code>51</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.GLUCOSE_MONITOR">
<td><h3 id="AppearanceCategory.GLUCOSE_MONITOR" class="add-link hide-from-toc">GLUCOSE_MONITOR</h3></td>
            <td><code>52</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.INSULIN_PUMP">
<td><h3 id="AppearanceCategory.INSULIN_PUMP" class="add-link hide-from-toc">INSULIN_PUMP</h3></td>
            <td><code>53</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.MEDICATION_DELIVERY">
<td><h3 id="AppearanceCategory.MEDICATION_DELIVERY" class="add-link hide-from-toc">MEDICATION_DELIVERY</h3></td>
            <td><code>54</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.SPIROMETER">
<td><h3 id="AppearanceCategory.SPIROMETER" class="add-link hide-from-toc">SPIROMETER</h3></td>
            <td><code>55</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.SPORTS_ACTIVITY">
<td><h3 id="AppearanceCategory.SPORTS_ACTIVITY" class="add-link hide-from-toc">SPORTS_ACTIVITY</h3></td>
            <td><code>81</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.INDUSTRIAL_MEASUREMENT_DEVICE">
<td><h3 id="AppearanceCategory.INDUSTRIAL_MEASUREMENT_DEVICE" class="add-link hide-from-toc">INDUSTRIAL_MEASUREMENT_DEVICE</h3></td>
            <td><code>82</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.INDUSTRIAL_TOOLS">
<td><h3 id="AppearanceCategory.INDUSTRIAL_TOOLS" class="add-link hide-from-toc">INDUSTRIAL_TOOLS</h3></td>
            <td><code>83</code></td>
            <td></td>
        </tr>
        <tr id="AppearanceCategory.COOKWARE_DEVICE">
<td><h3 id="AppearanceCategory.COOKWARE_DEVICE" class="add-link hide-from-toc">COOKWARE_DEVICE</h3></td>
            <td><code>84</code></td>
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
        <tr id="APPEARANCE_CATEGORY_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/appearance.fidl;l=652">APPEARANCE_CATEGORY_MASK</a></td>
                <td>
                    <code>65472</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Bitmask for the 10-bit category field (bits 15-6) of an <a class='link' href='#Appearance'>Appearance</a> value.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="APPEARANCE_CATEGORY_SHIFT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/appearance.fidl;l=648">APPEARANCE_CATEGORY_SHIFT</a></td>
                <td>
                    <code>6</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Bit shift to extract the 10-bit category field (bits 15-6) from an <a class='link' href='#Appearance'>Appearance</a> value.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="APPEARANCE_SUBCATEGORY_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/appearance.fidl;l=656">APPEARANCE_SUBCATEGORY_MASK</a></td>
                <td>
                    <code>63</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Bitmask for the 6-bit subcategory field (bits 5-0) of an <a class='link' href='#Appearance'>Appearance</a> value.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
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
