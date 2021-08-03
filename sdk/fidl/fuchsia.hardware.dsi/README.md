<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.dsi



## **PROTOCOLS**

## Dsi {#Dsi}
*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.dsi/dsi.fidl;l=9)*



### Connect {#Dsi.Connect}

<p>This function takes the server end of a FIDL connection that will serve
fuchsia.hardware.dsi.</p>
<p>This is meant to be used by the display driver. This connection will stay
open and valid throughout the lifecycle of the display driver.</p>
<p>The protocol only accepts one client at a time.
Returns ZX_OK upon successful connection.</p>


#### Request {#Dsi.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>server</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#Dsi.Connect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## DsiBase {#DsiBase}
*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=78)*



### SendCmd {#DsiBase.SendCmd}

<p>This function is used to send a MIPI-DSI command.</p>


#### Request {#DsiBase.SendCmd_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cmd</code></td>
            <td>
                <code><a class='link' href='#MipiDsiCmd'>MipiDsiCmd</a></code>
            </td>
        </tr><tr>
            <td><code>txdata</code></td>
            <td>
                <code>vector&lt;uint8&gt;[64]</code>
            </td>
        </tr></table>


#### Response {#DsiBase.SendCmd_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DsiBase_SendCmd_Result'>DsiBase_SendCmd_Result</a></code>
            </td>
        </tr></table>

## DsiExtended {#DsiExtended}
*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=89)*



### Config {#DsiExtended.Config}

<p>This function is used to configure all the DSI parameters needed to operated in both
Command and Video Mode.</p>


#### Request {#DsiExtended.Config_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dsi_config</code></td>
            <td>
                <code><a class='link' href='#DsiConfig'>DsiConfig</a></code>
            </td>
        </tr></table>


#### Response {#DsiExtended.Config_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DsiExtended_Config_Result'>DsiExtended_Config_Result</a></code>
            </td>
        </tr></table>

### EnableBist {#DsiExtended.EnableBist}

<p>This function enables Built-In Self-Test (BIST) pattern generation.</p>


#### Request {#DsiExtended.EnableBist_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pattern</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#DsiExtended.EnableBist_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DsiExtended_EnableBist_Result'>DsiExtended_EnableBist_Result</a></code>
            </td>
        </tr></table>

### IsPoweredUp {#DsiExtended.IsPoweredUp}

<p>This function returns true if the DSI IP block is powered on and not in reset.</p>


#### Request {#DsiExtended.IsPoweredUp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DsiExtended.IsPoweredUp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>on</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### PhyConfig {#DsiExtended.PhyConfig}

<p>This function configures the MIPI D-PHY block if it exists within the DSI IP block.</p>


#### Request {#DsiExtended.PhyConfig_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dsi_config</code></td>
            <td>
                <code><a class='link' href='#DsiConfig'>DsiConfig</a></code>
            </td>
        </tr></table>


#### Response {#DsiExtended.PhyConfig_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DsiExtended_PhyConfig_Result'>DsiExtended_PhyConfig_Result</a></code>
            </td>
        </tr></table>

### PhyPowerDown {#DsiExtended.PhyPowerDown}

<p>This function is used to power down the MIPI D-PHY block.</p>


#### Request {#DsiExtended.PhyPowerDown_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DsiExtended.PhyPowerDown_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### PhyPowerUp {#DsiExtended.PhyPowerUp}

<p>This function is used to power up the MIPI D-PHY block.</p>


#### Request {#DsiExtended.PhyPowerUp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DsiExtended.PhyPowerUp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### PhySendCode {#DsiExtended.PhySendCode}

<p>This function is used to communicate with the MIPI D-PHY block.</p>


#### Request {#DsiExtended.PhySendCode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>parameter</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#DsiExtended.PhySendCode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### PhyWaitForReady {#DsiExtended.PhyWaitForReady}

<p>This function returns ZX_OK once MIPI D-PHY block is ready. MIPI D-PHY block is
considered ready once the LOCK Bit and StopStateClk bit are set.</p>


#### Request {#DsiExtended.PhyWaitForReady_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DsiExtended.PhyWaitForReady_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DsiExtended_PhyWaitForReady_Result'>DsiExtended_PhyWaitForReady_Result</a></code>
            </td>
        </tr></table>

### PowerDown {#DsiExtended.PowerDown}

<p>This function is called to power down the DSI interface.</p>


#### Request {#DsiExtended.PowerDown_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DsiExtended.PowerDown_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### PowerUp {#DsiExtended.PowerUp}

<p>This function is called to power up the DSI interface.</p>


#### Request {#DsiExtended.PowerUp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DsiExtended.PowerUp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### PrintDsiRegisters {#DsiExtended.PrintDsiRegisters}

<p>This function prints the value of all DSI IP block registers.</p>


#### Request {#DsiExtended.PrintDsiRegisters_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DsiExtended.PrintDsiRegisters_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### ReadReg {#DsiExtended.ReadReg}

<p>This function returns the value of any register within the DSI IP block.</p>


#### Request {#DsiExtended.ReadReg_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reg</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#DsiExtended.ReadReg_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DsiExtended_ReadReg_Result'>DsiExtended_ReadReg_Result</a></code>
            </td>
        </tr></table>

### Reset {#DsiExtended.Reset}

<p>This function resets the DSI IP block.</p>


#### Request {#DsiExtended.Reset_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DsiExtended.Reset_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SendCmd {#DsiExtended.SendCmd}

<p>This function is used to send a MIPI-DSI command.</p>


#### Request {#DsiExtended.SendCmd_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cmd</code></td>
            <td>
                <code><a class='link' href='#MipiDsiCmd'>MipiDsiCmd</a></code>
            </td>
        </tr><tr>
            <td><code>txdata</code></td>
            <td>
                <code>vector&lt;uint8&gt;[64]</code>
            </td>
        </tr></table>


#### Response {#DsiExtended.SendCmd_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DsiBase_SendCmd_Result'>DsiBase_SendCmd_Result</a></code>
            </td>
        </tr></table>

### SetMode {#DsiExtended.SetMode}

<p>This function is used to change modes between Video and Command.</p>


#### Request {#DsiExtended.SetMode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#DsiMode'>DsiMode</a></code>
            </td>
        </tr></table>


#### Response {#DsiExtended.SetMode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### WriteReg {#DsiExtended.WriteReg}

<p>This function allows writing to any register within the DSI IP block. This could be used
for debug purposes during development stages.</p>


#### Request {#DsiExtended.WriteReg_Request}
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


#### Response {#DsiExtended.WriteReg_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DsiExtended_WriteReg_Result'>DsiExtended_WriteReg_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### DsiBase_SendCmd_Response  {#DsiBase_SendCmd_Response data-text="DsiBase_SendCmd_Response"}
*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=83)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DsiBase_SendCmd_Response.rxdata">
            <td><code>rxdata</code></td>
            <td>
                <code>vector&lt;uint8&gt;[64]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DsiExtended_Config_Response  {#DsiExtended_Config_Response data-text="DsiExtended_Config_Response"}
*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=95)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### DsiExtended_EnableBist_Response  {#DsiExtended_EnableBist_Response data-text="DsiExtended_EnableBist_Response"}
*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=141)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### DsiExtended_PhyConfig_Response  {#DsiExtended_PhyConfig_Response data-text="DsiExtended_PhyConfig_Response"}
*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=113)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### DsiExtended_PhyWaitForReady_Response  {#DsiExtended_PhyWaitForReady_Response data-text="DsiExtended_PhyWaitForReady_Response"}
*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=125)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### DsiExtended_ReadReg_Response  {#DsiExtended_ReadReg_Response data-text="DsiExtended_ReadReg_Response"}
*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=135)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DsiExtended_ReadReg_Response.val">
            <td><code>val</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DsiExtended_WriteReg_Response  {#DsiExtended_WriteReg_Response data-text="DsiExtended_WriteReg_Response"}
*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=131)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### ColorCode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ColorCode}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=23)*

<p>Supported color codes for the DSI interface</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ColorCode.PACKED_16BIT_565">
            <td><code>PACKED_16BIT_565</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ColorCode.PACKED_18BIT_666">
            <td><code>PACKED_18BIT_666</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ColorCode.LOOSE_24BIT_666">
            <td><code>LOOSE_24BIT_666</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="ColorCode.PACKED_24BIT_888">
            <td><code>PACKED_24BIT_888</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### DsiMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#DsiMode}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=10)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DsiMode.VIDEO">
            <td><code>VIDEO</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="DsiMode.COMMAND">
            <td><code>COMMAND</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### VideoMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#VideoMode}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=16)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="VideoMode.NON_BURST_PULSE">
            <td><code>NON_BURST_PULSE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="VideoMode.NON_BURST_EVENT">
            <td><code>NON_BURST_EVENT</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="VideoMode.BURST">
            <td><code>BURST</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### DisplaySetting  {#DisplaySetting data-text="DisplaySetting"}


*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=32)*

<p>Vendor-provided configurations based on hardware/lcd type.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DisplaySetting.lane_num">
            <td>1</td>
            <td><code>lane_num</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="DisplaySetting.bit_rate_max">
            <td>2</td>
            <td><code>bit_rate_max</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="DisplaySetting.clock_factor">
            <td>3</td>
            <td><code>clock_factor</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="DisplaySetting.lcd_clock">
            <td>4</td>
            <td><code>lcd_clock</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="DisplaySetting.h_active">
            <td>5</td>
            <td><code>h_active</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="DisplaySetting.v_active">
            <td>6</td>
            <td><code>v_active</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="DisplaySetting.h_period">
            <td>7</td>
            <td><code>h_period</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="DisplaySetting.v_period">
            <td>8</td>
            <td><code>v_period</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="DisplaySetting.hsync_width">
            <td>9</td>
            <td><code>hsync_width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="DisplaySetting.hsync_bp">
            <td>10</td>
            <td><code>hsync_bp</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="DisplaySetting.hsync_pol">
            <td>11</td>
            <td><code>hsync_pol</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="DisplaySetting.vsync_width">
            <td>12</td>
            <td><code>vsync_width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="DisplaySetting.vsync_bp">
            <td>13</td>
            <td><code>vsync_bp</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="DisplaySetting.vsync_pol">
            <td>14</td>
            <td><code>vsync_pol</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>

### DsiConfig  {#DsiConfig data-text="DsiConfig"}


*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=61)*

<p>Complete MIPI-DSI and MIPI D-PHY configuration information</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DsiConfig.display_setting">
            <td>1</td>
            <td><code>display_setting</code></td>
            <td>
                <code><a class='link' href='#DisplaySetting'>DisplaySetting</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DsiConfig.video_mode_type">
            <td>2</td>
            <td><code>video_mode_type</code></td>
            <td>
                <code><a class='link' href='#VideoMode'>VideoMode</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DsiConfig.color_coding">
            <td>3</td>
            <td><code>color_coding</code></td>
            <td>
                <code><a class='link' href='#ColorCode'>ColorCode</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DsiConfig.vendor_config">
            <td>4</td>
            <td><code>vendor_config</code></td>
            <td>
                <code><a class='link' href='#VendorConfig'>VendorConfig</a></code>
            </td>
            <td>
</td>
        </tr></table>

### MipiDsiCmd  {#MipiDsiCmd data-text="MipiDsiCmd"}


*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=69)*

<p>Generic MIPI-DSI command structure</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="MipiDsiCmd.virtual_channel_id">
            <td>1</td>
            <td><code>virtual_channel_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
        </tr><tr id="MipiDsiCmd.dsi_data_type">
            <td>2</td>
            <td><code>dsi_data_type</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
        </tr><tr id="MipiDsiCmd.write_length">
            <td>3</td>
            <td><code>write_length</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="MipiDsiCmd.expected_read_length">
            <td>4</td>
            <td><code>expected_read_length</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="MipiDsiCmd.flags">
            <td>5</td>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>

### VendorConfig  {#VendorConfig data-text="VendorConfig"}


*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=50)*

<p>Vendor specific data</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="VendorConfig.lp_escape_time">
            <td>1</td>
            <td><code>lp_escape_time</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="VendorConfig.lp_cmd_pkt_size">
            <td>2</td>
            <td><code>lp_cmd_pkt_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="VendorConfig.phy_timer_clkhs_to_lp">
            <td>3</td>
            <td><code>phy_timer_clkhs_to_lp</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="VendorConfig.phy_timer_clklp_to_hs">
            <td>4</td>
            <td><code>phy_timer_clklp_to_hs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="VendorConfig.phy_timer_hs_to_lp">
            <td>5</td>
            <td><code>phy_timer_hs_to_lp</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="VendorConfig.phy_timer_lp_to_hs">
            <td>6</td>
            <td><code>phy_timer_lp_to_hs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="VendorConfig.auto_clklane">
            <td>7</td>
            <td><code>auto_clklane</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### DsiBase_SendCmd_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DsiBase_SendCmd_Result data-text="DsiBase_SendCmd_Result"}
*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=83)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DsiBase_SendCmd_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DsiBase_SendCmd_Response'>DsiBase_SendCmd_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DsiBase_SendCmd_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DsiExtended_Config_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DsiExtended_Config_Result data-text="DsiExtended_Config_Result"}
*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=95)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DsiExtended_Config_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DsiExtended_Config_Response'>DsiExtended_Config_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DsiExtended_Config_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DsiExtended_EnableBist_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DsiExtended_EnableBist_Result data-text="DsiExtended_EnableBist_Result"}
*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=141)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DsiExtended_EnableBist_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DsiExtended_EnableBist_Response'>DsiExtended_EnableBist_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DsiExtended_EnableBist_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DsiExtended_PhyConfig_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DsiExtended_PhyConfig_Result data-text="DsiExtended_PhyConfig_Result"}
*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=113)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DsiExtended_PhyConfig_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DsiExtended_PhyConfig_Response'>DsiExtended_PhyConfig_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DsiExtended_PhyConfig_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DsiExtended_PhyWaitForReady_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DsiExtended_PhyWaitForReady_Result data-text="DsiExtended_PhyWaitForReady_Result"}
*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=125)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DsiExtended_PhyWaitForReady_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DsiExtended_PhyWaitForReady_Response'>DsiExtended_PhyWaitForReady_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DsiExtended_PhyWaitForReady_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DsiExtended_ReadReg_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DsiExtended_ReadReg_Result data-text="DsiExtended_ReadReg_Result"}
*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=135)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DsiExtended_ReadReg_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DsiExtended_ReadReg_Response'>DsiExtended_ReadReg_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DsiExtended_ReadReg_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DsiExtended_WriteReg_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DsiExtended_WriteReg_Result data-text="DsiExtended_WriteReg_Result"}
*Defined in [fuchsia.hardware.dsi/dsi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=131)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DsiExtended_WriteReg_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DsiExtended_WriteReg_Response'>DsiExtended_WriteReg_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DsiExtended_WriteReg_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_PAYLOAD_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dsi/dsi.fidl;l=7">MAX_PAYLOAD_SIZE</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



