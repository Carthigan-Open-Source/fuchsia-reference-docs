[TOC]

# fuchsia.hardware.dsiimpl


## **PROTOCOLS**

## DsiImpl {#DsiImpl}
*Defined in [fuchsia.hardware.dsiimpl/dsiimpl.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.dsiimpl/dsiimpl.banjo;l=82)*


### Config {#fuchsia.hardware.dsiimpl/DsiImpl.Config}

<p>This function is used to configure all the DSI parameters needed to operated in both
Command and Video Mode</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dsi_config</code></td>
            <td>
                <code><a class='link' href='#DsiConfig'>DsiConfig</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### EnableBist {#fuchsia.hardware.dsiimpl/DsiImpl.EnableBist}

<p>This function enable BIST pattern generation. This is useful during development stages</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pattern</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### IsPoweredUp {#fuchsia.hardware.dsiimpl/DsiImpl.IsPoweredUp}

<p>This function return true if the DSI block is powered on and not in reset</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>on</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### PhyConfig {#fuchsia.hardware.dsiimpl/DsiImpl.PhyConfig}

<p>This function configures the PHY IP (inf within the DSI block)</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dsi_config</code></td>
            <td>
                <code><a class='link' href='#DsiConfig'>DsiConfig</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### PhyPowerDown {#fuchsia.hardware.dsiimpl/DsiImpl.PhyPowerDown}

<p>This function is used to power up the MIPI D-PHY block</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### PhyPowerUp {#fuchsia.hardware.dsiimpl/DsiImpl.PhyPowerUp}

<p>This function is used to power up the MIPI D-PHY block</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### PhySendCode {#fuchsia.hardware.dsiimpl/DsiImpl.PhySendCode}

<p>This function is used to communicate the MIPI D-PHY</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### PhyWaitForReady {#fuchsia.hardware.dsiimpl/DsiImpl.PhyWaitForReady}

<p>This function checks two things in order to decide whether the PHY is
ready or not. LOCK Bit and StopStateClk bit. According to spec, once these
are set, PHY has completed initialization</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### PowerDown {#fuchsia.hardware.dsiimpl/DsiImpl.PowerDown}

<p>This function is called to power down the DSI interface</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### PowerUp {#fuchsia.hardware.dsiimpl/DsiImpl.PowerUp}

<p>This function is called to power up the DSI interface</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### PrintDsiRegisters {#fuchsia.hardware.dsiimpl/DsiImpl.PrintDsiRegisters}

<p>This function prints the value of all DSI registers</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### ReadReg {#fuchsia.hardware.dsiimpl/DsiImpl.ReadReg}

<p>This function returns the value of any register within the DSI IP block</p>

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
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>val</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### Reset {#fuchsia.hardware.dsiimpl/DsiImpl.Reset}

<p>This function resets the DSI IP block</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SendCmd {#fuchsia.hardware.dsiimpl/DsiImpl.SendCmd}

<p>This function is used to send a MIPI-DSI command through the DSI block</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cmd</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#MipiDsiCmd'>MipiDsiCmd</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetMode {#fuchsia.hardware.dsiimpl/DsiImpl.SetMode}

<p>This function is used to change modes between Video and Command.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#DsiMode'>DsiMode</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### WriteReg {#fuchsia.hardware.dsiimpl/DsiImpl.WriteReg}

<p>This function allows writing to any register within the DSI block. This could be used
for debug purposes during development stages without needing to modify the DSI IMPL
protocol or to write to registers that don't really belong in the DSI IP block.</p>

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
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### DesignwareConfig {#DesignwareConfig}
*Defined in [fuchsia.hardware.dsiimpl/dsiimpl.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.dsiimpl/dsiimpl.banjo;l=49)*

<p>This structure contains designware specific data</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DesignwareConfig.lp_escape_time">
            <td><code>lp_escape_time</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DesignwareConfig.lp_cmd_pkt_size">
            <td><code>lp_cmd_pkt_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DesignwareConfig.phy_timer_clkhs_to_lp">
            <td><code>phy_timer_clkhs_to_lp</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DesignwareConfig.phy_timer_clklp_to_hs">
            <td><code>phy_timer_clklp_to_hs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DesignwareConfig.phy_timer_hs_to_lp">
            <td><code>phy_timer_hs_to_lp</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DesignwareConfig.phy_timer_lp_to_hs">
            <td><code>phy_timer_lp_to_hs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DesignwareConfig.auto_clklane">
            <td><code>auto_clklane</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DisplaySetting {#DisplaySetting}
*Defined in [fuchsia.hardware.dsiimpl/dsiimpl.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.dsiimpl/dsiimpl.banjo;l=31)*

<p>This structure is populated based on hardware/lcd type. Its values come from vendor.
This table is the top level structure used to populated all DSI configuration registers</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DisplaySetting.lane_num">
            <td><code>lane_num</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DisplaySetting.bit_rate_max">
            <td><code>bit_rate_max</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DisplaySetting.clock_factor">
            <td><code>clock_factor</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DisplaySetting.lcd_clock">
            <td><code>lcd_clock</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DisplaySetting.h_active">
            <td><code>h_active</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DisplaySetting.v_active">
            <td><code>v_active</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DisplaySetting.h_period">
            <td><code>h_period</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DisplaySetting.v_period">
            <td><code>v_period</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DisplaySetting.hsync_width">
            <td><code>hsync_width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DisplaySetting.hsync_bp">
            <td><code>hsync_bp</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DisplaySetting.hsync_pol">
            <td><code>hsync_pol</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DisplaySetting.vsync_width">
            <td><code>vsync_width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DisplaySetting.vsync_bp">
            <td><code>vsync_bp</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DisplaySetting.vsync_pol">
            <td><code>vsync_pol</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DsiConfig {#DsiConfig}
*Defined in [fuchsia.hardware.dsiimpl/dsiimpl.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.dsiimpl/dsiimpl.banjo;l=60)*

<p>This structure contains information that the DSI block needs from the MIPI D-PHY</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DsiConfig.display_setting">
            <td><code>display_setting</code></td>
            <td>
                <code><a class='link' href='#DisplaySetting'>DisplaySetting</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DsiConfig.video_mode_type">
            <td><code>video_mode_type</code></td>
            <td>
                <code><a class='link' href='#VideoMode'>VideoMode</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DsiConfig.color_coding">
            <td><code>color_coding</code></td>
            <td>
                <code><a class='link' href='#ColorCode'>ColorCode</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DsiConfig.vendor_config">
            <td><code>vendor_config</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MipiDsiCmd {#MipiDsiCmd}
*Defined in [fuchsia.hardware.dsiimpl/dsiimpl.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.dsiimpl/dsiimpl.banjo;l=68)*

<p>This is the generic MIPI-DSI command structure</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MipiDsiCmd.virt_chn_id">
            <td><code>virt_chn_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MipiDsiCmd.dsi_data_type">
            <td><code>dsi_data_type</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MipiDsiCmd.pld_data">
            <td><code>pld_data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MipiDsiCmd.rsp_data">
            <td><code>rsp_data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MipiDsiCmd.flags">
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### ColorCode {#ColorCode}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.dsiimpl/dsiimpl.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.dsiimpl/dsiimpl.banjo;l=22)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ColorCode.PACKED_16BIT_565">
            <td><code>PACKED_16BIT_565</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="ColorCode.PACKED_18BIT_666">
            <td><code>PACKED_18BIT_666</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="ColorCode.LOOSE_24BIT_666">
            <td><code>LOOSE_24BIT_666</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="ColorCode.PACKED_24BIT_888">
            <td><code>PACKED_24BIT_888</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>

### DsiMode {#DsiMode}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.dsiimpl/dsiimpl.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.dsiimpl/dsiimpl.banjo;l=9)*

<p>This enum is used to configure DSI interface in either Video or Command mode</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DsiMode.VIDEO">
            <td><code>VIDEO</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="DsiMode.COMMAND">
            <td><code>COMMAND</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>

### VideoMode {#VideoMode}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.dsiimpl/dsiimpl.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.dsiimpl/dsiimpl.banjo;l=15)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="VideoMode.NON_BURST_PULSE">
            <td><code>NON_BURST_PULSE</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="VideoMode.NON_BURST_EVENT">
            <td><code>NON_BURST_EVENT</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="VideoMode.BURST">
            <td><code>BURST</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>











