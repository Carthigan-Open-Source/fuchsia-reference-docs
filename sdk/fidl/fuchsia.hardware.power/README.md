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



## **STRUCTS**



## **ENUMS**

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











