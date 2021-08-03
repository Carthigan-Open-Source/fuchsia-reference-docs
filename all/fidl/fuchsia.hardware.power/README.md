<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.power



## **PROTOCOLS**

## Power {#Power}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.power/power.fidl;l=15)*



### GetCurrentVoltage {#Power.GetCurrentVoltage}

<p>Get current voltage in uV.</p>


#### Request {#Power.GetCurrentVoltage_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Power.GetCurrentVoltage_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>current_voltage</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetPowerDomainStatus {#Power.GetPowerDomainStatus}

<p>Get power domain status</p>


#### Request {#Power.GetPowerDomainStatus_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Power.GetPowerDomainStatus_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#PowerDomainStatus'>PowerDomainStatus</a></code>
            </td>
        </tr></table>

### GetSupportedVoltageRange {#Power.GetSupportedVoltageRange}

<p>Get Supported Voltage Range. min and max are in micorVolts(uV)</p>


#### Request {#Power.GetSupportedVoltageRange_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Power.GetSupportedVoltageRange_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>min</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>max</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### ReadPmicCtrlReg {#Power.ReadPmicCtrlReg}

<p>Read ctrl register of PMIC</p>


#### Request {#Power.ReadPmicCtrlReg_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reg_addr</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Power.ReadPmicCtrlReg_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### RegisterPowerDomain {#Power.RegisterPowerDomain}

<p>Register the callee for this power domain. The callee will be registered until
UnregisterPowerDomain is called. Any voltage changes to the power domain will
be made considering the min_needed_voltage(in uV) and max_supported_voltage(in uV) published here.
If voltages mentioned are out of supported voltage range of domain(obtained by calling
GetSupportedVoltageRange), the callee will be registered with the supported voltage range.</p>


#### Request {#Power.RegisterPowerDomain_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>min_needed_voltage</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>max_supported_voltage</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Power.RegisterPowerDomain_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### RequestVoltage {#Power.RequestVoltage}

<p>Request a particular voltage. The actual_voltage is the voltage that the power domain
is transitioned to after considering supported voltage ranges of all the registered
dependents. &quot;voltage&quot; should be in uV.</p>


#### Request {#Power.RequestVoltage_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>voltage</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Power.RequestVoltage_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>actual_voltage</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### UnregisterPowerDomain {#Power.UnregisterPowerDomain}

<p>Unregister the callee for this power domain. The callee will no longer be considered as
a dependent of this power domain.</p>


#### Request {#Power.UnregisterPowerDomain_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Power.UnregisterPowerDomain_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### WritePmicCtrlReg {#Power.WritePmicCtrlReg}

<p>Write to ctrl register of PMIC</p>


#### Request {#Power.WritePmicCtrlReg_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reg_addr</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Power.WritePmicCtrlReg_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## Source {#Source}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=60)*



### GetBatteryInfo {#Source.GetBatteryInfo}

<p>Get battery info. Only supported if type == PowerType::BATTERY.</p>


#### Request {#Source.GetBatteryInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Source.GetBatteryInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#BatteryInfo'>BatteryInfo</a></code>
            </td>
        </tr></table>

### GetPowerInfo {#Source.GetPowerInfo}

<p>Get device info.</p>


#### Request {#Source.GetPowerInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Source.GetPowerInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#SourceInfo'>SourceInfo</a></code>
            </td>
        </tr></table>

### GetStateChangeEvent {#Source.GetStateChangeEvent}

<p>Get an event to receive state change notifications on. ZX_USER_SIGNAL_0 is
asserted when power_info_t.state is changed. It is deasserted when the
state is read via <code>GetPowerInfo</code>.</p>


#### Request {#Source.GetStateChangeEvent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Source.GetStateChangeEvent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**

### BatteryInfo  {#BatteryInfo data-text="BatteryInfo"}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=31)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BatteryInfo.unit">
            <td><code>unit</code></td>
            <td>
                <code><a class='link' href='#BatteryUnit'>BatteryUnit</a></code>
            </td>
            <td><p>capacity unit. all voltage fields are in millivolts</p>

</td>
            <td>No default</td>
        </tr><tr id="BatteryInfo.design_capacity">
            <td><code>design_capacity</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>nominal capacity of a new battery</p>

</td>
            <td>No default</td>
        </tr><tr id="BatteryInfo.last_full_capacity">
            <td><code>last_full_capacity</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>predicted battery capacity when fully charged</p>

</td>
            <td>No default</td>
        </tr><tr id="BatteryInfo.design_voltage">
            <td><code>design_voltage</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>nominal voltage of a new battery</p>

</td>
            <td>No default</td>
        </tr><tr id="BatteryInfo.capacity_warning">
            <td><code>capacity_warning</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>capacity when the device will generate a warning notification</p>

</td>
            <td>No default</td>
        </tr><tr id="BatteryInfo.capacity_low">
            <td><code>capacity_low</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>capacity when the device will generate a low battery notification</p>

</td>
            <td>No default</td>
        </tr><tr id="BatteryInfo.capacity_granularity_low_warning">
            <td><code>capacity_granularity_low_warning</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>the smallest increment the battery is capable of measuring between the
low and warning capacities</p>

</td>
            <td>No default</td>
        </tr><tr id="BatteryInfo.capacity_granularity_warning_full">
            <td><code>capacity_granularity_warning_full</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>the smallest increment the battery is capable of measuring between the low
and warning capacities</p>

</td>
            <td>No default</td>
        </tr><tr id="BatteryInfo.present_rate">
            <td><code>present_rate</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>below fields are in units specified the <code>unit</code> field.
charging/discharging rate in the capacity unit. positive is charging,
negative is discharging</p>

</td>
            <td>No default</td>
        </tr><tr id="BatteryInfo.remaining_capacity">
            <td><code>remaining_capacity</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BatteryInfo.present_voltage">
            <td><code>present_voltage</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SourceInfo  {#SourceInfo data-text="SourceInfo"}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=18)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SourceInfo.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#PowerType'>PowerType</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SourceInfo.state">
            <td><code>state</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### BatteryUnit [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BatteryUnit}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=23)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BatteryUnit.MW">
            <td><code>MW</code></td>
            <td><code>0</code></td>
            <td><p>Milliwatts</p>

</td>
        </tr><tr id="BatteryUnit.MA">
            <td><code>MA</code></td>
            <td><code>1</code></td>
            <td><p>Milliamps</p>

</td>
        </tr></table>

### PowerDomainStatus [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PowerDomainStatus}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.power/power.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PowerDomainStatus.DISABLED">
            <td><code>DISABLED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="PowerDomainStatus.ENABLED">
            <td><code>ENABLED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### PowerType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PowerType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=7)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PowerType.AC">
            <td><code>AC</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="PowerType.BATTERY">
            <td><code>BATTERY</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="POWER_STATE_CHARGING">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=14">POWER_STATE_CHARGING</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="POWER_STATE_CRITICAL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=15">POWER_STATE_CRITICAL</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="POWER_STATE_DISCHARGING">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=13">POWER_STATE_DISCHARGING</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="POWER_STATE_ONLINE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=12">POWER_STATE_ONLINE</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    
</table>



