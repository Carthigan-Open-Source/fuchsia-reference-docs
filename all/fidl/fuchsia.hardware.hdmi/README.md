[TOC]

# fuchsia.hardware.hdmi


## **PROTOCOLS**

## Hdmi {#Hdmi}
*Defined in [fuchsia.hardware.hdmi/hdmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.hdmi/hdmi.fidl;l=9)*


### Connect {#fuchsia.hardware.hdmi/Hdmi.Connect}

<p>Pass a channel handle to the hdmi driver to connect to its
FIDL interface.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>server_chan</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## Hdmi {#Hdmi}
*Defined in [fuchsia.hardware.hdmi/hdmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.hdmi/hdmi.fidl;l=67)*


### EdidTransfer {#fuchsia.hardware.hdmi/Hdmi.EdidTransfer}

<p>Similar to I2C FIDL.
Write and read segments of data for EDID.</p>
<p>The <code>ops</code> vector specifies the type (write or read) and address of each segment.
The <code>write_segments_data</code> vector of segments specifies the data to write for each write
segment. Each segment itself is a vector of uint8s, so <code>write_segments_data</code> is a vector of
vectors of uint8s.
The <code>read_segments_length</code> vector specifies the length of the read segments.
If there is no error, <code>read_segments_data</code> returns a vector of segments, with each segment
data itself returned in vectors.</p>
<p>For a simple I2C read, for instance 2 bytes write followed by one byte read,
<code>segments_is_write</code> would be a vector with 2 elements: true, false and
<code>write_segments_data</code> would be a vector with 1 element including the 2 bytes address of the
read. Upon success <code>read_segments_data</code> would return a vector with one element, the byte
read.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ops</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EdidOp'>EdidOp</a>&gt;[8]</code>
            </td>
        </tr><tr>
            <td><code>write_segments_data</code></td>
            <td>
                <code>vector&lt;vector&lt;uint8&gt;&gt;[8]</code>
            </td>
        </tr><tr>
            <td><code>read_segments_length</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Hdmi_EdidTransfer_Result'>Hdmi_EdidTransfer_Result</a></code>
            </td>
        </tr></table>

### EnableBist {#fuchsia.hardware.hdmi/Hdmi.EnableBist}

<p>This function enable BIST pattern generation. This is useful during development stages</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>display_id</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>pattern</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Hdmi_EnableBist_Result'>Hdmi_EnableBist_Result</a></code>
            </td>
        </tr></table>

### IsPoweredUp {#fuchsia.hardware.hdmi/Hdmi.IsPoweredUp}

<p>This function return true if the HDMI block is powered on and not in reset</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>display_id</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>on</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### ModeSet {#fuchsia.hardware.hdmi/Hdmi.ModeSet}

<p>This function is called upon HDMI display change</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>display_id</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#DisplayMode'>DisplayMode</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Hdmi_ModeSet_Result'>Hdmi_ModeSet_Result</a></code>
            </td>
        </tr></table>

### PowerDown {#fuchsia.hardware.hdmi/Hdmi.PowerDown}

<p>This function is called to power down the HDMI interface
Should be called only once on shut down.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>display_id</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### PowerUp {#fuchsia.hardware.hdmi/Hdmi.PowerUp}

<p>This function is called to power up the HDMI interface
Should be called once on boot. Any future calls should do nothing.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>display_id</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Hdmi_PowerUp_Result'>Hdmi_PowerUp_Result</a></code>
            </td>
        </tr></table>

### PrintHdmiRegisters {#fuchsia.hardware.hdmi/Hdmi.PrintHdmiRegisters}

<p>This function prints the value of all HDMI registers</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### ReadReg {#fuchsia.hardware.hdmi/Hdmi.ReadReg}

<p>This function returns the value of any register within the HDMI IP block</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reg</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>val</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### Reset {#fuchsia.hardware.hdmi/Hdmi.Reset}

<p>This function resets the HDMI IP block</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>display_id</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Hdmi_Reset_Result'>Hdmi_Reset_Result</a></code>
            </td>
        </tr></table>

### WriteReg {#fuchsia.hardware.hdmi/Hdmi.WriteReg}

<p>This function allows writing to any register within the HDMI block. This could be used
for debug purposes during development stages without needing to modify the HDMI IMPL
protocol or to write to registers that don't really belong in the HDMI IP block.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reg</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>val</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### ColorParam {#ColorParam}
*Defined in [fuchsia.hardware.hdmi/hdmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.hdmi/hdmi.fidl;l=48)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ColorParam.input_color_format">
            <td><code>input_color_format</code></td>
            <td>
                <code><a class='link' href='#ColorFormat'>ColorFormat</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ColorParam.output_color_format">
            <td><code>output_color_format</code></td>
            <td>
                <code><a class='link' href='#ColorFormat'>ColorFormat</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ColorParam.color_depth">
            <td><code>color_depth</code></td>
            <td>
                <code><a class='link' href='#ColorDepth'>ColorDepth</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### EdidOp {#EdidOp}
*Defined in [fuchsia.hardware.hdmi/hdmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.hdmi/hdmi.fidl;l=62)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EdidOp.address">
            <td><code>address</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="EdidOp.is_write">
            <td><code>is_write</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Hdmi_EdidTransfer_Response {#Hdmi_EdidTransfer_Response}
*Defined in [fuchsia.hardware.hdmi/hdmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.hdmi/hdmi.fidl;l=101)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Hdmi_EdidTransfer_Response.read_segments_data">
            <td><code>read_segments_data</code></td>
            <td>
                <code>vector&lt;vector&lt;uint8&gt;&gt;[8]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Hdmi_EnableBist_Response {#Hdmi_EnableBist_Response}
*Defined in [fuchsia.hardware.hdmi/hdmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.hdmi/hdmi.fidl;l=113)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Hdmi_ModeSet_Response {#Hdmi_ModeSet_Response}
*Defined in [fuchsia.hardware.hdmi/hdmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.hdmi/hdmi.fidl;l=80)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Hdmi_PowerUp_Response {#Hdmi_PowerUp_Response}
*Defined in [fuchsia.hardware.hdmi/hdmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.hdmi/hdmi.fidl;l=70)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Hdmi_Reset_Response {#Hdmi_Reset_Response}
*Defined in [fuchsia.hardware.hdmi/hdmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.hdmi/hdmi.fidl;l=77)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StandardDisplayMode {#StandardDisplayMode}
*Defined in [fuchsia.hardware.hdmi/hdmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.hdmi/hdmi.fidl;l=20)*

<p>The video parameters which specify the display mode.
Should be the same as display-controller.banjo</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StandardDisplayMode.pixel_clock_10khz">
            <td><code>pixel_clock_10khz</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StandardDisplayMode.h_addressable">
            <td><code>h_addressable</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StandardDisplayMode.h_front_porch">
            <td><code>h_front_porch</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StandardDisplayMode.h_sync_pulse">
            <td><code>h_sync_pulse</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StandardDisplayMode.h_blanking">
            <td><code>h_blanking</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StandardDisplayMode.v_addressable">
            <td><code>v_addressable</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StandardDisplayMode.v_front_porch">
            <td><code>v_front_porch</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StandardDisplayMode.v_sync_pulse">
            <td><code>v_sync_pulse</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StandardDisplayMode.v_blanking">
            <td><code>v_blanking</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StandardDisplayMode.flags">
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>A bitmask of MODE_FLAG_* values</p>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### ColorDepth {#ColorDepth}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.hdmi/hdmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.hdmi/hdmi.fidl;l=35)*

<p>supported color depth values for color_param's input_color_format and output_color format fields</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ColorDepth.CD_24B">
            <td><code>CD_24B</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="ColorDepth.CD_30B">
            <td><code>CD_30B</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr id="ColorDepth.CD_36B">
            <td><code>CD_36B</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr><tr id="ColorDepth.CD_48B">
            <td><code>CD_48B</code></td>
            <td><code>7</code></td>
            <td></td>
        </tr></table>

### ColorFormat {#ColorFormat}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.hdmi/hdmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.hdmi/hdmi.fidl;l=43)*

<p>supported color format values for color_param's color_depth field</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ColorFormat.CF_RGB">
            <td><code>CF_RGB</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="ColorFormat.CF_444">
            <td><code>CF_444</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### DisplayMode {#DisplayMode}


*Defined in [fuchsia.hardware.hdmi/hdmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.hdmi/hdmi.fidl;l=54)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DisplayMode.mode">
            <td>1</td>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#StandardDisplayMode'>StandardDisplayMode</a></code>
            </td>
            <td></td>
        </tr><tr id="DisplayMode.color">
            <td>2</td>
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='#ColorParam'>ColorParam</a></code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### Hdmi_EdidTransfer_Result {#Hdmi_EdidTransfer_Result}
*Defined in [fuchsia.hardware.hdmi/hdmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.hdmi/hdmi.fidl;l=101)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Hdmi_EdidTransfer_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Hdmi_EdidTransfer_Response'>Hdmi_EdidTransfer_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Hdmi_EdidTransfer_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Hdmi_EnableBist_Result {#Hdmi_EnableBist_Result}
*Defined in [fuchsia.hardware.hdmi/hdmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.hdmi/hdmi.fidl;l=113)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Hdmi_EnableBist_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Hdmi_EnableBist_Response'>Hdmi_EnableBist_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Hdmi_EnableBist_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Hdmi_ModeSet_Result {#Hdmi_ModeSet_Result}
*Defined in [fuchsia.hardware.hdmi/hdmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.hdmi/hdmi.fidl;l=80)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Hdmi_ModeSet_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Hdmi_ModeSet_Response'>Hdmi_ModeSet_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Hdmi_ModeSet_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Hdmi_PowerUp_Result {#Hdmi_PowerUp_Result}
*Defined in [fuchsia.hardware.hdmi/hdmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.hdmi/hdmi.fidl;l=70)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Hdmi_PowerUp_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Hdmi_PowerUp_Response'>Hdmi_PowerUp_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Hdmi_PowerUp_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Hdmi_Reset_Result {#Hdmi_Reset_Result}
*Defined in [fuchsia.hardware.hdmi/hdmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.hdmi/hdmi.fidl;l=77)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Hdmi_Reset_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Hdmi_Reset_Response'>Hdmi_Reset_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Hdmi_Reset_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### ModeFlag {#ModeFlag}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.hdmi/hdmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.hdmi/hdmi.fidl;l=10)*

<p>constants for display_config's mode_flags field
Should be the same as display-controller.banjo</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ModeFlag.VSYNC_POSITIVE">
            <td>VSYNC_POSITIVE</td>
            <td>1</td>
            <td></td>
        </tr><tr id="ModeFlag.HSYNC_POSITIVE">
            <td>HSYNC_POSITIVE</td>
            <td>2</td>
            <td></td>
        </tr><tr id="ModeFlag.INTERLACED">
            <td>INTERLACED</td>
            <td>4</td>
            <td></td>
        </tr><tr id="ModeFlag.ALTERNATING_VBLANK">
            <td>ALTERNATING_VBLANK</td>
            <td>8</td>
            <td></td>
        </tr><tr id="ModeFlag.DOUBLE_CLOCKED">
            <td>DOUBLE_CLOCKED</td>
            <td>16</td>
            <td></td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_COUNT_SEGMENTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.hdmi/hdmi.fidl;l=60">MAX_COUNT_SEGMENTS</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_TRANSFER_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.hdmi/hdmi.fidl;l=59">MAX_TRANSFER_SIZE</a></td>
            <td>
                    <code>8196</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



