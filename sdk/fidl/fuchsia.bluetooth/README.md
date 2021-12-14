<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.bluetooth





## **STRUCTS**

### Address  {#Address data-text="Address"}
*Defined in [fuchsia.bluetooth/address.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/address.fidl;l=15)*

<p>Represents a 48-bit Bluetooth Device Address.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Address.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#AddressType'>AddressType</a></code>
            </td>
            <td><p>Type of the device address.</p>

</td>
            <td>No default</td>
        </tr><tr id="Address.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>uint8[6]</code>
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
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Bool.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DeviceClass  {#DeviceClass data-text="DeviceClass"}
*Defined in [fuchsia.bluetooth/device_class.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=13)*

<p>The &quot;Class of Device/Service&quot; is a variable-format field that defines the category of a
Bluetooth device. The bitfield is divided into segments called &quot;major service class&quot;,
&quot;major device class&quot;, and &quot;minor device class&quot;.</p>
<p>No assumptions about the specific functionality or characteristics of any application should be
based solely on its inclusion within a Major or Minor device class. For more information, see
https://www.bluetooth.com/specifications/assigned-numbers/baseband.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeviceClass.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Error  {#Error data-text="Error"}
*Defined in [fuchsia.bluetooth/deprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/deprecated.fidl;l=42)*

<p><b>DEPRECATED </b>- Use protocol specific error enums instead</p>


<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Error.error_code">
            <td><code>error_code</code></td>
            <td>
                <code><a class='link' href='#ErrorCode'>ErrorCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Error.protocol_error_code">
            <td><code>protocol_error_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Error.description">
            <td><code>description</code></td>
            <td>
                <code>string?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### HostId  {#HostId data-text="HostId"}
*Defined in [fuchsia.bluetooth/id.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/id.fidl;l=7)*

<p>64-bit unique value used by the system to identify host adapters.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HostId.value">
            <td><code>value</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Int8  {#Int8 data-text="Int8"}
*Defined in [fuchsia.bluetooth/deprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/deprecated.fidl;l=15)*

<p><b>DEPRECATED </b></p>


<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Int8.value">
            <td><code>value</code></td>
            <td>
                <code>int8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PeerId  {#PeerId data-text="PeerId"}
*Defined in [fuchsia.bluetooth/id.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/id.fidl;l=12)*

<p>64-bit unique value used by the system to identify peer devices.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PeerId.value">
            <td><code>value</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Status  {#Status data-text="Status"}
*Defined in [fuchsia.bluetooth/deprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/deprecated.fidl;l=60)*

<p><b>DEPRECATED </b>- Use protocol specific error enums and the &#x27;error&#x27; syntax instead</p>


<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Status.error">
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### UInt16  {#UInt16 data-text="UInt16"}
*Defined in [fuchsia.bluetooth/deprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/deprecated.fidl;l=20)*

<p><b>DEPRECATED </b></p>


<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UInt16.value">
            <td><code>value</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Uuid  {#Uuid data-text="Uuid"}
*Defined in [fuchsia.bluetooth/uuid.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/uuid.fidl;l=9)*

<p>Represents a Bluetooth UUID in its 128-bit canonical form. While the Bluetooth standard supports
16- and 32-bit short form UUIDs over the wire, the Fuchsia FIDL libraries require all UUIDs to
be represented in their canonical 128-bit form.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Uuid.value">
            <td><code>value</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td><p>The UUID bytes in little-endian order.</p>

</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### AddressType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AddressType}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth/address.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/address.fidl;l=6)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AddressType.PUBLIC">
            <td><code>PUBLIC</code></td>
            <td><code>1</code></td>
            <td><p>LE public device address or <code>BR/EDR</code> <code>BD_ADDR</code>.</p>

</td>
        </tr><tr id="AddressType.RANDOM">
            <td><code>RANDOM</code></td>
            <td><code>2</code></td>
            <td><p>LE private or static random device address.</p>

</td>
        </tr></table>

### Appearance [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Appearance}
Type: <code>uint16</code>

*Defined in [fuchsia.bluetooth/appearance.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/appearance.fidl;l=12)*

<p>Possible values for the LE Appearance property which describes the external
appearance of a peer at a high level.
(See the Bluetooth assigned-numbers document:
https://www.bluetooth.com/specifications/gatt/viewer?attributeXmlFile=org.bluetooth.characteristic.gap.appearance.xml)
This enum is flexible as newer devices may use new appearance values and in the future the
assigned numbers document may have additional entries.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Appearance.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="Appearance.PHONE">
            <td><code>PHONE</code></td>
            <td><code>64</code></td>
            <td>
</td>
        </tr><tr id="Appearance.COMPUTER">
            <td><code>COMPUTER</code></td>
            <td><code>128</code></td>
            <td>
</td>
        </tr><tr id="Appearance.WATCH">
            <td><code>WATCH</code></td>
            <td><code>192</code></td>
            <td>
</td>
        </tr><tr id="Appearance.WATCH_SPORTS">
            <td><code>WATCH_SPORTS</code></td>
            <td><code>193</code></td>
            <td>
</td>
        </tr><tr id="Appearance.CLOCK">
            <td><code>CLOCK</code></td>
            <td><code>256</code></td>
            <td>
</td>
        </tr><tr id="Appearance.DISPLAY">
            <td><code>DISPLAY</code></td>
            <td><code>320</code></td>
            <td>
</td>
        </tr><tr id="Appearance.REMOTE_CONTROL">
            <td><code>REMOTE_CONTROL</code></td>
            <td><code>384</code></td>
            <td>
</td>
        </tr><tr id="Appearance.EYE_GLASSES">
            <td><code>EYE_GLASSES</code></td>
            <td><code>448</code></td>
            <td>
</td>
        </tr><tr id="Appearance.TAG">
            <td><code>TAG</code></td>
            <td><code>512</code></td>
            <td>
</td>
        </tr><tr id="Appearance.KEYRING">
            <td><code>KEYRING</code></td>
            <td><code>576</code></td>
            <td>
</td>
        </tr><tr id="Appearance.MEDIA_PLAYER">
            <td><code>MEDIA_PLAYER</code></td>
            <td><code>640</code></td>
            <td>
</td>
        </tr><tr id="Appearance.BARCODE_SCANNER">
            <td><code>BARCODE_SCANNER</code></td>
            <td><code>704</code></td>
            <td>
</td>
        </tr><tr id="Appearance.THERMOMETER">
            <td><code>THERMOMETER</code></td>
            <td><code>768</code></td>
            <td>
</td>
        </tr><tr id="Appearance.THERMOMETER_EAR">
            <td><code>THERMOMETER_EAR</code></td>
            <td><code>769</code></td>
            <td>
</td>
        </tr><tr id="Appearance.HEART_RATE_SENSOR">
            <td><code>HEART_RATE_SENSOR</code></td>
            <td><code>832</code></td>
            <td>
</td>
        </tr><tr id="Appearance.HEART_RATE_SENSOR_BELT">
            <td><code>HEART_RATE_SENSOR_BELT</code></td>
            <td><code>833</code></td>
            <td>
</td>
        </tr><tr id="Appearance.BLOOD_PRESSURE">
            <td><code>BLOOD_PRESSURE</code></td>
            <td><code>896</code></td>
            <td>
</td>
        </tr><tr id="Appearance.BLOOD_PRESSURE_ARM">
            <td><code>BLOOD_PRESSURE_ARM</code></td>
            <td><code>897</code></td>
            <td>
</td>
        </tr><tr id="Appearance.BLOOD_PRESSURE_WRIST">
            <td><code>BLOOD_PRESSURE_WRIST</code></td>
            <td><code>898</code></td>
            <td>
</td>
        </tr><tr id="Appearance.HID">
            <td><code>HID</code></td>
            <td><code>960</code></td>
            <td>
</td>
        </tr><tr id="Appearance.HID_KEYBOARD">
            <td><code>HID_KEYBOARD</code></td>
            <td><code>961</code></td>
            <td>
</td>
        </tr><tr id="Appearance.HID_MOUSE">
            <td><code>HID_MOUSE</code></td>
            <td><code>962</code></td>
            <td>
</td>
        </tr><tr id="Appearance.HID_JOYSTICK">
            <td><code>HID_JOYSTICK</code></td>
            <td><code>963</code></td>
            <td>
</td>
        </tr><tr id="Appearance.HID_GAMEPAD">
            <td><code>HID_GAMEPAD</code></td>
            <td><code>964</code></td>
            <td>
</td>
        </tr><tr id="Appearance.HID_DIGITIZER_TABLET">
            <td><code>HID_DIGITIZER_TABLET</code></td>
            <td><code>965</code></td>
            <td>
</td>
        </tr><tr id="Appearance.HID_CARD_READER">
            <td><code>HID_CARD_READER</code></td>
            <td><code>966</code></td>
            <td>
</td>
        </tr><tr id="Appearance.HID_DIGITAL_PEN">
            <td><code>HID_DIGITAL_PEN</code></td>
            <td><code>967</code></td>
            <td>
</td>
        </tr><tr id="Appearance.HID_BARCODE_SCANNER">
            <td><code>HID_BARCODE_SCANNER</code></td>
            <td><code>968</code></td>
            <td>
</td>
        </tr><tr id="Appearance.GLUCOSE_METER">
            <td><code>GLUCOSE_METER</code></td>
            <td><code>1024</code></td>
            <td>
</td>
        </tr><tr id="Appearance.RUNNING_WALKING_SENSOR">
            <td><code>RUNNING_WALKING_SENSOR</code></td>
            <td><code>1088</code></td>
            <td>
</td>
        </tr><tr id="Appearance.RUNNING_WALKING_SENSOR_IN_SHOE">
            <td><code>RUNNING_WALKING_SENSOR_IN_SHOE</code></td>
            <td><code>1089</code></td>
            <td>
</td>
        </tr><tr id="Appearance.RUNNING_WALKING_SENSOR_ON_SHOE">
            <td><code>RUNNING_WALKING_SENSOR_ON_SHOE</code></td>
            <td><code>1090</code></td>
            <td>
</td>
        </tr><tr id="Appearance.RUNNING_WALKING_SENSOR_ON_HIP">
            <td><code>RUNNING_WALKING_SENSOR_ON_HIP</code></td>
            <td><code>1091</code></td>
            <td>
</td>
        </tr><tr id="Appearance.CYCLING">
            <td><code>CYCLING</code></td>
            <td><code>1152</code></td>
            <td>
</td>
        </tr><tr id="Appearance.CYCLING_COMPUTER">
            <td><code>CYCLING_COMPUTER</code></td>
            <td><code>1153</code></td>
            <td>
</td>
        </tr><tr id="Appearance.CYCLING_SPEED_SENSOR">
            <td><code>CYCLING_SPEED_SENSOR</code></td>
            <td><code>1154</code></td>
            <td>
</td>
        </tr><tr id="Appearance.CYCLING_CADENCE_SENSOR">
            <td><code>CYCLING_CADENCE_SENSOR</code></td>
            <td><code>1155</code></td>
            <td>
</td>
        </tr><tr id="Appearance.CYCLING_POWER_SENSOR">
            <td><code>CYCLING_POWER_SENSOR</code></td>
            <td><code>1156</code></td>
            <td>
</td>
        </tr><tr id="Appearance.CYCLING_SPEED_AND_CADENCE_SENSOR">
            <td><code>CYCLING_SPEED_AND_CADENCE_SENSOR</code></td>
            <td><code>1157</code></td>
            <td>
</td>
        </tr><tr id="Appearance.PULSE_OXIMETER">
            <td><code>PULSE_OXIMETER</code></td>
            <td><code>3136</code></td>
            <td>
</td>
        </tr><tr id="Appearance.PULSE_OXIMETER_FINGERTIP">
            <td><code>PULSE_OXIMETER_FINGERTIP</code></td>
            <td><code>3137</code></td>
            <td>
</td>
        </tr><tr id="Appearance.PULSE_OXIMETER_WRIST">
            <td><code>PULSE_OXIMETER_WRIST</code></td>
            <td><code>3138</code></td>
            <td>
</td>
        </tr><tr id="Appearance.WEIGHT_SCALE">
            <td><code>WEIGHT_SCALE</code></td>
            <td><code>3200</code></td>
            <td>
</td>
        </tr><tr id="Appearance.PERSONAL_MOBILITY">
            <td><code>PERSONAL_MOBILITY</code></td>
            <td><code>3264</code></td>
            <td>
</td>
        </tr><tr id="Appearance.PERSONAL_MOBILITY_WHEELCHAIR">
            <td><code>PERSONAL_MOBILITY_WHEELCHAIR</code></td>
            <td><code>3265</code></td>
            <td>
</td>
        </tr><tr id="Appearance.PERSONAL_MOBILITY_SCOOTER">
            <td><code>PERSONAL_MOBILITY_SCOOTER</code></td>
            <td><code>3266</code></td>
            <td>
</td>
        </tr><tr id="Appearance.GLUCOSE_MONITOR">
            <td><code>GLUCOSE_MONITOR</code></td>
            <td><code>3328</code></td>
            <td>
</td>
        </tr><tr id="Appearance.SPORTS_ACTIVITY">
            <td><code>SPORTS_ACTIVITY</code></td>
            <td><code>5184</code></td>
            <td>
</td>
        </tr><tr id="Appearance.SPORTS_ACTIVITY_LOCATION_DISPLAY">
            <td><code>SPORTS_ACTIVITY_LOCATION_DISPLAY</code></td>
            <td><code>5185</code></td>
            <td>
</td>
        </tr><tr id="Appearance.SPORTS_ACTIVITY_LOCATION_AND_NAV_DISPLAY">
            <td><code>SPORTS_ACTIVITY_LOCATION_AND_NAV_DISPLAY</code></td>
            <td><code>5186</code></td>
            <td>
</td>
        </tr><tr id="Appearance.SPORTS_ACTIVITY_LOCATION_POD">
            <td><code>SPORTS_ACTIVITY_LOCATION_POD</code></td>
            <td><code>5187</code></td>
            <td>
</td>
        </tr><tr id="Appearance.SPORTS_ACTIVITY_LOCATION_AND_NAV_POD">
            <td><code>SPORTS_ACTIVITY_LOCATION_AND_NAV_POD</code></td>
            <td><code>5188</code></td>
            <td>
</td>
        </tr></table>

### ConnectionRole [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ConnectionRole}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth/connection_role.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/connection_role.fidl;l=9)*

<p>Refers to the role of a Bluetooth device (local or peer) in a physical channel piconet. See
<a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/docs/vocabulary.md">Bluetooth Vocabulary Guide</a>
for more information.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ConnectionRole.LEADER">
            <td><code>LEADER</code></td>
            <td><code>1</code></td>
            <td><p>The role of the device that defines the piconet physical channel in BR/EDR or the
&quot;initiating&quot; device in LE.</p>

</td>
        </tr><tr id="ConnectionRole.FOLLOWER">
            <td><code>FOLLOWER</code></td>
            <td><code>2</code></td>
            <td><p>The role of a device that synchronizes to the piconet physical channel in BR/EDR or the
&quot;advertising&quot; device in LE.</p>

</td>
        </tr></table>

### ErrorCode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ErrorCode}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth/deprecated.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/deprecated.fidl;l=25)*

<p><b>DEPRECATED </b>- Use protocol specific error enums and zx.status instead</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ErrorCode.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="ErrorCode.FAILED">
            <td><code>FAILED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ErrorCode.CANCELED">
            <td><code>CANCELED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ErrorCode.IN_PROGRESS">
            <td><code>IN_PROGRESS</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="ErrorCode.TIMED_OUT">
            <td><code>TIMED_OUT</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="ErrorCode.NOT_FOUND">
            <td><code>NOT_FOUND</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="ErrorCode.NOT_SUPPORTED">
            <td><code>NOT_SUPPORTED</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="ErrorCode.BLUETOOTH_NOT_AVAILABLE">
            <td><code>BLUETOOTH_NOT_AVAILABLE</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="ErrorCode.BAD_STATE">
            <td><code>BAD_STATE</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="ErrorCode.INVALID_ARGUMENTS">
            <td><code>INVALID_ARGUMENTS</code></td>
            <td><code>9</code></td>
            <td>
</td>
        </tr><tr id="ErrorCode.ALREADY">
            <td><code>ALREADY</code></td>
            <td><code>10</code></td>
            <td>
</td>
        </tr><tr id="ErrorCode.PROTOCOL_ERROR">
            <td><code>PROTOCOL_ERROR</code></td>
            <td><code>11</code></td>
            <td>
</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAJOR_DEVICE_CLASS_AUDIO_VIDEO">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=24">MAJOR_DEVICE_CLASS_AUDIO_VIDEO</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAJOR_DEVICE_CLASS_COMPUTER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=21">MAJOR_DEVICE_CLASS_COMPUTER</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAJOR_DEVICE_CLASS_HEALTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=29">MAJOR_DEVICE_CLASS_HEALTH</a></td>
            <td>
                    <code>2304</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAJOR_DEVICE_CLASS_IMAGING">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=26">MAJOR_DEVICE_CLASS_IMAGING</a></td>
            <td>
                    <code>1536</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAJOR_DEVICE_CLASS_LAN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=23">MAJOR_DEVICE_CLASS_LAN</a></td>
            <td>
                    <code>768</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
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
            <td>
</td>
        </tr>
    <tr id="MAJOR_DEVICE_CLASS_PERIPHERAL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=25">MAJOR_DEVICE_CLASS_PERIPHERAL</a></td>
            <td>
                    <code>1280</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAJOR_DEVICE_CLASS_PHONE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=22">MAJOR_DEVICE_CLASS_PHONE</a></td>
            <td>
                    <code>512</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAJOR_DEVICE_CLASS_TOY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=28">MAJOR_DEVICE_CLASS_TOY</a></td>
            <td>
                    <code>2048</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAJOR_DEVICE_CLASS_UNCATEGORIZED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=30">MAJOR_DEVICE_CLASS_UNCATEGORIZED</a></td>
            <td>
                    <code>7936</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAJOR_DEVICE_CLASS_WEARABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_class.fidl;l=27">MAJOR_DEVICE_CLASS_WEARABLE</a></td>
            <td>
                    <code>1792</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_DEVICE_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_name.fidl;l=8">MAX_DEVICE_NAME_LENGTH</a></td>
            <td>
                    <code>248</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The maximum length of a device name. This value was selected based on the HCI and GAP
specifications (v5.2, Vol 4, Part E, 7.3.11 and Vol 3, Part C, 12.1).</p>

</td>
        </tr>
    <tr id="UUID_STRING_REPRESENTATION_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/deprecated.fidl;l=67">UUID_STRING_REPRESENTATION_LENGTH</a></td>
            <td>
                    <code>36</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The size of the standard string representation for a UUID. This value is based on the canonical
36-character 8-4-4-4-12 format defined in IETF RFC4122 Section 3.</p>

</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DeviceName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/device_name.fidl;l=11">DeviceName</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_DEVICE_NAME_LENGTH'>MAX_DEVICE_NAME_LENGTH</a></code>]</td>
            <td><p>Alias for a Bluetooth device name.</p>

</td>
        </tr><tr id="PeerIdString">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/deprecated.fidl;l=73">PeerIdString</a></td>
            <td>
                <code>string</code>[<code>16</code>]</td>
            <td><p><b>DEPRECATED </b>- Use fuchsia.bluetooth/PeerId instead</p>
</td>
        </tr><tr id="UuidString">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth/deprecated.fidl;l=70">UuidString</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#UUID_STRING_REPRESENTATION_LENGTH'>UUID_STRING_REPRESENTATION_LENGTH</a></code>]</td>
            <td><p><b>DEPRECATED </b>- Use fuchsia.bluetooth/Uuid instead</p>
</td>
        </tr></table>

