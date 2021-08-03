<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.midi



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.midi/midi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.midi/midi.fidl;l=18)*



### GetInfo {#Device.GetInfo}

<p>Get information about the type of MIDI device</p>


#### Request {#Device.GetInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#Info'>Info</a></code>
            </td>
        </tr></table>

### Read {#Device.Read}

<p>Reads data from the midi device. Only applicable if GetInfo returns
is_source.</p>


#### Request {#Device.Read_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.Read_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_Read_Result'>Device_Read_Result</a></code>
            </td>
        </tr></table>

### Write {#Device.Write}

<p>Writes data to the midi device. Only applicable if GetInfo returns
is_sink.</p>


#### Request {#Device.Write_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response {#Device.Write_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_Write_Result'>Device_Write_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Device_Read_Response  {#Device_Read_Response data-text="Device_Read_Response"}
*Defined in [fuchsia.hardware.midi/midi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.midi/midi.fidl;l=26)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_Read_Response.event">
            <td><code>event</code></td>
            <td>
                <code>vector&lt;uint8&gt;[3]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_Write_Response  {#Device_Write_Response data-text="Device_Write_Response"}
*Defined in [fuchsia.hardware.midi/midi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.midi/midi.fidl;l=34)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Info  {#Info data-text="Info"}
*Defined in [fuchsia.hardware.midi/midi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.midi/midi.fidl;l=9)*

<p>Describes what type of MIDI device an implementation of Device represents</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Info.is_sink">
            <td><code>is_sink</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not this device is a MIDI sink</p>

</td>
            <td>No default</td>
        </tr><tr id="Info.is_source">
            <td><code>is_source</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not this device is a MIDI source</p>

</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### Device_Read_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_Read_Result data-text="Device_Read_Result"}
*Defined in [fuchsia.hardware.midi/midi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.midi/midi.fidl;l=26)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_Read_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Read_Response'>Device_Read_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_Read_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_Write_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_Write_Result data-text="Device_Write_Result"}
*Defined in [fuchsia.hardware.midi/midi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.midi/midi.fidl;l=34)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_Write_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Write_Response'>Device_Write_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_Write_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="READ_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.midi/midi.fidl;l=16">READ_SIZE</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



