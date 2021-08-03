<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.serial



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=57)*

<p>Legacy synchronous device interface.
New drivers should implement NewDevice instead.</p>


### GetClass {#Device.GetClass}

<p>Lookup what type of serial device this is.</p>


#### Request {#Device.GetClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_class</code></td>
            <td>
                <code><a class='link' href='#Class'>Class</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Device.SetConfig_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## NewDevice {#NewDevice}
*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=74)*

<p>FIDL device utilizing the new asynchronous serial driver
instead of the synchronous FDIO-backed read/write interface.
New drivers should implement this instead of the Device interface above.</p>


### GetClass {#NewDevice.GetClass}

<p>Lookup what type of serial device this is.</p>


#### Request {#NewDevice.GetClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#NewDevice.GetClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_class</code></td>
            <td>
                <code><a class='link' href='#Class'>Class</a></code>
            </td>
        </tr></table>

### Read {#NewDevice.Read}

<p>Reads data from the serial port</p>


#### Request {#NewDevice.Read_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#NewDevice.Read_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#NewDevice_Read_Result'>NewDevice_Read_Result</a></code>
            </td>
        </tr></table>

### SetConfig {#NewDevice.SetConfig}

<p>Set the configuration of this serial device.</p>


#### Request {#NewDevice.SetConfig_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#Config'>Config</a></code>
            </td>
        </tr></table>


#### Response {#NewDevice.SetConfig_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Write {#NewDevice.Write}

<p>Writes data to the serial port</p>


#### Request {#NewDevice.Write_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response {#NewDevice.Write_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#NewDevice_Write_Result'>NewDevice_Write_Result</a></code>
            </td>
        </tr></table>

## NewDeviceProxy {#NewDeviceProxy}
*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=89)*



### GetChannel {#NewDeviceProxy.GetChannel}



#### Request {#NewDeviceProxy.GetChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code>request&lt;<a class='link' href='#NewDevice'>NewDevice</a>&gt;</code>
            </td>
        </tr></table>



## Serial {#Serial}
*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.serial/serial.fidl;l=51)*

<p>High level serial protocol for use by client drivers.
When used with the platform device protocol, &quot;port&quot; will be relative to
the list of serial ports assigned to your device rather than the global
list of serial ports.</p>


### Config {#Serial.Config}

<p>Configures the given serial port.</p>


#### Request {#Serial.Config_Request}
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


#### Response {#Serial.Config_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetInfo {#Serial.GetInfo}



#### Request {#Serial.GetInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Serial.GetInfo_Response}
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
                <code><a class='link' href='#SerialPortInfo'>SerialPortInfo</a></code>
            </td>
        </tr></table>

### OpenSocket {#Serial.OpenSocket}

<p>Returns a socket that can be used for reading and writing data
from the given serial port.</p>


#### Request {#Serial.OpenSocket_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Serial.OpenSocket_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**

### Config  {#Config data-text="Config"}
*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=47)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Config.character_width">
            <td><code>character_width</code></td>
            <td>
                <code><a class='link' href='#CharacterWidth'>CharacterWidth</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Config.stop_width">
            <td><code>stop_width</code></td>
            <td>
                <code><a class='link' href='#StopWidth'>StopWidth</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Config.parity">
            <td><code>parity</code></td>
            <td>
                <code><a class='link' href='#Parity'>Parity</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Config.control_flow">
            <td><code>control_flow</code></td>
            <td>
                <code><a class='link' href='#FlowControl'>FlowControl</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Config.baud_rate">
            <td><code>baud_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### NewDevice_Read_Response  {#NewDevice_Read_Response data-text="NewDevice_Read_Response"}
*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=78)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NewDevice_Read_Response.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### NewDevice_Write_Response  {#NewDevice_Write_Response data-text="NewDevice_Write_Response"}
*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=85)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### SerialPortInfo  {#SerialPortInfo data-text="SerialPortInfo"}
*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.serial/serial.fidl;l=36)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SerialPortInfo.serial_class">
            <td><code>serial_class</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Values from the FIDL enum fuchsia.hardware.serial.Class</p>

</td>
            <td>No default</td>
        </tr><tr id="SerialPortInfo.serial_vid">
            <td><code>serial_vid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Vendor and product ID of hardware attached to this serial port,
or zero if not applicable.</p>

</td>
            <td>No default</td>
        </tr><tr id="SerialPortInfo.serial_pid">
            <td><code>serial_pid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### CharacterWidth [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#CharacterWidth}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=20)*

<p>Number of bits per character</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CharacterWidth.BITS_5">
            <td><code>BITS_5</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="CharacterWidth.BITS_6">
            <td><code>BITS_6</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="CharacterWidth.BITS_7">
            <td><code>BITS_7</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="CharacterWidth.BITS_8">
            <td><code>BITS_8</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### Class [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Class}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=9)*

<p>Description of what type of serial device this is</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Class.GENERIC">
            <td><code>GENERIC</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Class.BLUETOOTH_HCI">
            <td><code>BLUETOOTH_HCI</code></td>
            <td><code>2</code></td>
            <td><p>A Bluetooth host controller</p>

</td>
        </tr><tr id="Class.CONSOLE">
            <td><code>CONSOLE</code></td>
            <td><code>3</code></td>
            <td><p>An interactive console</p>

</td>
        </tr><tr id="Class.KERNEL_DEBUG">
            <td><code>KERNEL_DEBUG</code></td>
            <td><code>4</code></td>
            <td><p>Kernel debug serial</p>

</td>
        </tr></table>

### FlowControl [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FlowControl}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=41)*

<p>What flow control mechanism to use</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FlowControl.NONE">
            <td><code>NONE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="FlowControl.CTS_RTS">
            <td><code>CTS_RTS</code></td>
            <td><code>2</code></td>
            <td><p>Clear To Send/Request To Send</p>

</td>
        </tr></table>

### Parity [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Parity}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=34)*

<p>Which parity computation to use, if any.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Parity.NONE">
            <td><code>NONE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Parity.EVEN">
            <td><code>EVEN</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="Parity.ODD">
            <td><code>ODD</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### StopWidth [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#StopWidth}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=28)*

<p>Number of stop bits</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StopWidth.BITS_1">
            <td><code>BITS_1</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="StopWidth.BITS_2">
            <td><code>BITS_2</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### NewDevice_Read_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#NewDevice_Read_Result data-text="NewDevice_Read_Result"}
*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=78)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="NewDevice_Read_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#NewDevice_Read_Response'>NewDevice_Read_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="NewDevice_Read_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### NewDevice_Write_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#NewDevice_Write_Result data-text="NewDevice_Write_Result"}
*Defined in [fuchsia.hardware.serial/serial.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.serial/serial.fidl;l=85)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="NewDevice_Write_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#NewDevice_Write_Response'>NewDevice_Write_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="NewDevice_Write_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="SERIAL_DATA_BITS_5">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.serial/serial.fidl;l=11">SERIAL_DATA_BITS_5</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="SERIAL_DATA_BITS_6">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.serial/serial.fidl;l=12">SERIAL_DATA_BITS_6</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="SERIAL_DATA_BITS_7">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.serial/serial.fidl;l=13">SERIAL_DATA_BITS_7</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="SERIAL_DATA_BITS_8">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.serial/serial.fidl;l=14">SERIAL_DATA_BITS_8</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="SERIAL_DATA_BITS_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.serial/serial.fidl;l=15">SERIAL_DATA_BITS_MASK</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="SERIAL_FLOW_CTRL_CTS_RTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.serial/serial.fidl;l=30">SERIAL_FLOW_CTRL_CTS_RTS</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="SERIAL_FLOW_CTRL_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.serial/serial.fidl;l=31">SERIAL_FLOW_CTRL_MASK</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="SERIAL_FLOW_CTRL_NONE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.serial/serial.fidl;l=29">SERIAL_FLOW_CTRL_NONE</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="SERIAL_PARITY_EVEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.serial/serial.fidl;l=24">SERIAL_PARITY_EVEN</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="SERIAL_PARITY_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.serial/serial.fidl;l=26">SERIAL_PARITY_MASK</a></td>
            <td>
                    <code>24</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="SERIAL_PARITY_NONE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.serial/serial.fidl;l=23">SERIAL_PARITY_NONE</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="SERIAL_PARITY_ODD">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.serial/serial.fidl;l=25">SERIAL_PARITY_ODD</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="SERIAL_SET_BAUD_RATE_ONLY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.serial/serial.fidl;l=34">SERIAL_SET_BAUD_RATE_ONLY</a></td>
            <td>
                    <code>2147483648</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="SERIAL_STOP_BITS_1">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.serial/serial.fidl;l=18">SERIAL_STOP_BITS_1</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="SERIAL_STOP_BITS_2">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.serial/serial.fidl;l=19">SERIAL_STOP_BITS_2</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="SERIAL_STOP_BITS_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.serial/serial.fidl;l=20">SERIAL_STOP_BITS_MASK</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



