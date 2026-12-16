<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.serial

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=69)*
<p>A serial device.</p>


### GetClass {#Device.GetClass}

<p>Lookup what type of serial device this is.</p>



#### Request {#Device.GetClass_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetClass_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>device_class</code></td>
            <td>
                <code><a class='link' href='#Class'>Class</a></code>
            </td>
        </tr>
</table>

### Read {#Device.Read}

<p>Reads data from the serial port.</p>



#### Request {#Device.Read_Request}

&lt;EMPTY&gt;


#### Response {#Device.Read_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_Read_Result'>Device_Read_Result</a></code>
            </td>
        </tr>
</table>

### SetConfig {#Device.SetConfig}

<p>Set the configuration of this serial device.</p>



#### Request {#Device.SetConfig_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#Config'>Config</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.SetConfig_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
</table>

### Write {#Device.Write}

<p>Writes data to the serial port.</p>



#### Request {#Device.Write_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Device.Write_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_Write_Result'>Device_Write_Result</a></code>
            </td>
        </tr>
</table>

## DeviceProxy {#DeviceProxy}
*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=98)*


### GetChannel {#DeviceProxy.GetChannel}




#### Request {#DeviceProxy.GetChannel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>req</code></td>
            <td>
                <code>server_end:<a class='link' href='#Device'>Device</a></code>
            </td>
        </tr>
</table>



## **STRUCTS**

### Config  {#Config data-text="Config"}
*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=51)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Config.character_width">
            <td><code>character_width</code></td>
            <td>
                <code><a class='link' href='#CharacterWidth'>CharacterWidth</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Config.stop_width">
            <td><code>stop_width</code></td>
            <td>
                <code><a class='link' href='#StopWidth'>StopWidth</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Config.parity">
            <td><code>parity</code></td>
            <td>
                <code><a class='link' href='#Parity'>Parity</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Config.control_flow">
            <td><code>control_flow</code></td>
            <td>
                <code><a class='link' href='#FlowControl'>FlowControl</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Config.baud_rate">
            <td><code>baud_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_Read_Response  {#Device_Read_Response data-text="Device_Read_Response"}
*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=83)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_Read_Response.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_Write_Response  {#Device_Write_Response data-text="Device_Write_Response"}
*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=90)*

&lt;EMPTY&gt;

### SerialPortInfo  {#SerialPortInfo data-text="SerialPortInfo"}
*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=60)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SerialPortInfo.serial_class">
            <td><code>serial_class</code></td>
            <td>
                <code><a class='link' href='#Class'>Class</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SerialPortInfo.serial_vid">
            <td><code>serial_vid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Vendor and product ID of hardware attached to this serial port,
or zero if not applicable.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SerialPortInfo.serial_pid">
            <td><code>serial_pid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### CharacterWidth [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CharacterWidth data-text="CharacterWidth"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=24)*
<p>Number of bits per character</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CharacterWidth.BITS_5">
<td><h3 id="CharacterWidth.BITS_5" class="add-link hide-from-toc">BITS_5</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="CharacterWidth.BITS_6">
<td><h3 id="CharacterWidth.BITS_6" class="add-link hide-from-toc">BITS_6</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="CharacterWidth.BITS_7">
<td><h3 id="CharacterWidth.BITS_7" class="add-link hide-from-toc">BITS_7</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="CharacterWidth.BITS_8">
<td><h3 id="CharacterWidth.BITS_8" class="add-link hide-from-toc">BITS_8</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
</table>

### Class [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Class data-text="Class"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=11)*
<p>Description of what type of serial device this is
TODO(https://fxbug.dev/393643944): Consider replacing this enum.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Class.GENERIC">
<td><h3 id="Class.GENERIC" class="add-link hide-from-toc">GENERIC</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="Class.BLUETOOTH_HCI">
<td><h3 id="Class.BLUETOOTH_HCI" class="add-link hide-from-toc">BLUETOOTH_HCI</h3></td>
            <td><code>2</code></td>
            <td><p>A Bluetooth host controller</p>
</td>
        </tr>
        <tr id="Class.CONSOLE">
<td><h3 id="Class.CONSOLE" class="add-link hide-from-toc">CONSOLE</h3></td>
            <td><code>3</code></td>
            <td><p>An interactive console</p>
</td>
        </tr>
        <tr id="Class.KERNEL_DEBUG">
<td><h3 id="Class.KERNEL_DEBUG" class="add-link hide-from-toc">KERNEL_DEBUG</h3></td>
            <td><code>4</code></td>
            <td><p>Kernel debug serial</p>
</td>
        </tr>
        <tr id="Class.MCU">
<td><h3 id="Class.MCU" class="add-link hide-from-toc">MCU</h3></td>
            <td><code>5</code></td>
            <td><p>MCU serial connection</p>
</td>
        </tr>
</table>

### FlowControl [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#FlowControl data-text="FlowControl"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=45)*
<p>What flow control mechanism to use</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="FlowControl.NONE">
<td><h3 id="FlowControl.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="FlowControl.CTS_RTS">
<td><h3 id="FlowControl.CTS_RTS" class="add-link hide-from-toc">CTS_RTS</h3></td>
            <td><code>2</code></td>
            <td><p>Clear To Send/Request To Send</p>
</td>
        </tr>
</table>

### Parity [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Parity data-text="Parity"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=38)*
<p>Which parity computation to use, if any.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Parity.NONE">
<td><h3 id="Parity.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="Parity.EVEN">
<td><h3 id="Parity.EVEN" class="add-link hide-from-toc">EVEN</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="Parity.ODD">
<td><h3 id="Parity.ODD" class="add-link hide-from-toc">ODD</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### StopWidth [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#StopWidth data-text="StopWidth"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=32)*
<p>Number of stop bits</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="StopWidth.BITS_1">
<td><h3 id="StopWidth.BITS_1" class="add-link hide-from-toc">BITS_1</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="StopWidth.BITS_2">
<td><h3 id="StopWidth.BITS_2" class="add-link hide-from-toc">BITS_2</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>



## **UNIONS**

### Device_Read_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_Read_Result data-text="Device_Read_Result"}
*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=83)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_Read_Result.response">
<td><h3 id="Device_Read_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Read_Response'>Device_Read_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Read_Result.err">
<td><h3 id="Device_Read_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_Write_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_Write_Result data-text="Device_Write_Result"}
*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=90)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_Write_Result.response">
<td><h3 id="Device_Write_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Write_Response'>Device_Write_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Write_Result.err">
<td><h3 id="Device_Write_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=93)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=94">device</a></td>
            <td>
                <code>fuchsia.hardware.serial/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
